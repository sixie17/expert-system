# Expert System: Repository Report

Goal of this report: a short description of what exists in the repo and what is needed to build the **knowledge base** (KB). It does not explain how the existing code works internally.

---

## 1. The project in one paragraph

A C++20 expert system for propositional logic (42-style project, subject in `en.subject.pdf`). The program takes one input file with **rules**, **initial facts** (`=ABG`) and **queries** (`?GVX`). For each query it must answer **true / false / undetermined** using a **backward-chaining** inference engine. The chosen design is a **hypergraph** with shared sub-expressions (`A + B` stored once), described in `README.md`.

---

## 2. Current status

| Area | State |
|---|---|
| Lexer (`src/parser/Lexer.cpp`) | Done. Produces tokens for `A-Z + \| ^ ! => <=> ( ) = ?` and strips `#` comments. |
| Parser (`src/parser/Parser.cpp`) | Done for **rule lines** (builds an AST). Rejects `A => B => C`. |
| AST (`src/ast/*`) | Done: `AtomicNode`, `NotNode`, `OpNode`, `ASTVisitor` (prints tree only). |
| Reducer (`src/parser/Reducer.cpp`) | Done: pushes negations down to atoms (De Morgan etc.). |
| Tests (`tests/`) | Parser and reducer tests, run with `make test`. |
| Scenarios (`tests/scenarios/`) | **14 fake-data scenario files written** (easy -> medium -> complicated + 2 error cases). Not run yet, there is no KB or runner to run them against. See section 10. |
| Docs (`docs/ast`, `docs/parser`) | Written. `docs/hypergraph.md` is **empty**. |
| **KB, hypergraph, inference, observer, cache** | **Not started.** Every file is an empty stub (0 lines). |
| `main.cpp` | Debug driver only: hardcoded `examples/example1.txt`, prints AST + reduced AST. No CLI argument. |
| `visualizer/main.py` | Empty. |

### Empty stubs (the work still to do)
- `include/expert_system/kb/IKnowledgeBase.hpp`, `src/kb/KnowledgeBaseBuilder.cpp`
- `include/expert_system/hypergraph/IHypergraph.hpp`, `src/hypergraph/HyperEdge.cpp`, `HyperGraphOps.cpp`
- `include/expert_system/inference/IInferenceEngine.hpp`, `src/inference/InferenceEngine.cpp`, `ExpressionParser.cpp`
- `include/expert_system/observer/IEngineObserver.hpp`, `src/observer/AuditLogger.cpp`, `StateTracker.cpp`
- `src/cache/CacheManager.cpp`, `Serializer.cpp`

These are commented out in the `Makefile` `SRCS` list. Uncomment each one as you implement it. Note the Makefile comment says `HypergraphOps.cpp` but the file is `HyperGraphOps.cpp` (case mismatch, it will fail to build on Linux).

---

## 3. What the parser gives you (the KB's input)

Pipeline per line: `Lexer -> Parser -> Reducer`.

```cpp
auto ast = Parser::parseLine(line, lineNumber); // nullptr for empty/comment-only line
auto reduced = Reducer::reduce(std::move(ast));
```

### AST node types (`include/expert_system/ast/`)
- `AtomicNode`: a fact letter, `getSymbol()`.
- `NotNode`: `!`, only `getRightNode()`.
- `OpNode`: binary, `getType()` in `AND OR XOR IMPLIES IFaoF`, `getLeftNode()` / `getRightNode()`.
- All nodes are `std::unique_ptr<IASTNode>`, check `getType()` then `static_cast`.
- To traverse, switch on `getType()` (example in `docs/ast/README.md`).

### What a reduced rule looks like
- `=>` and `<=>` stay at the **root** (only one per level, so a rule is `LEFT => RIGHT` or `LEFT <=> RIGHT`).
- Inside each side, only `+ | ^` and `!` remain, and `!` applies **only to atoms** (`!A`, never `!(A+B)`).
- Reduction rules: `!(A+B) -> !A|!B`, `!(A|B) -> !A+!B`, `!(A^B) -> !A^B`, `!(A=>B) -> A+!B`, `!(A<=>B) -> A^B`, `!!A -> A`.
- Caveat: a `=>` nested **inside** a side (e.g. `A + (C => D)`) is legal for the parser and stays as an `IMPLIES` node under the root. The KB builder must either handle or reject it.

---

## 4. What is NOT handled yet (needed before the KB can be filled)

1. **Input file structure.** The lexer knows `=` (initial facts) and `?` (queries), but **no code parses those lines**: `INITIAL_FACTS` / `QUERIES` tokens are never used outside the lexer. `Parser::parseLine` on `=ABG` or `?GVX` will not give facts/queries. You need a small file-level reader that:
   - sends rule lines to `Parser::parseLine`,
   - reads the `=` line into a set of true facts (a bare `=` means none),
   - reads the `?` line into a list of queries,
   - reports errors (missing `=`/`?`, duplicates, bad letters, line numbers).
2. **Command-line argument.** The subject requires `./expert_system <file>`. `main` currently ignores `argv`.
3. **Comment handling inside lines** works (lexer cuts at `#`), and spaces are ignored, as the subject requires.
4. `examples/example1.txt` has the `=` and `?` lines **commented out** and contains lines that are not valid rules (`A + (C => D) + (C | B)` has no root `=>`). Complete example files now exist in `tests/scenarios/` (see sections 7 and 10).

---

## 5. What the knowledge base needs to contain

From the subject, the KB must be able to answer, for each query: true / false / undetermined. So it must store:

### 5.1 Data to store
| Item | Description |
|---|---|
| **Fact nodes** | One per letter `A-Z` (max 26). |
| **Expression nodes** | One per distinct sub-expression (`A+B`, `!C`, `A|B`, `V^W`...), **deduplicated** (hash-consing: same structure = same node). This is the point of the hypergraph design. |
| **Rule hyperedges** | One per rule: connects the premise node(s) to the conclusion node(s). |
| **Initial facts** | Set of letters known true. Everything else defaults to false. |
| **Queries** | List of letters to answer. |
| **Truth state per node** | `TRUE / FALSE / UNDETERMINED` (3-valued), plus "being visited" marker for cycle detection. |

### 5.2 Rule handling decisions you must make
- **`A <=> B`**: store as two edges, `A => B` and `B => A` (bonus, but the example file uses it).
- **AND in conclusion** (`A => B + C`): split into `A => B` and `A => C`. (Mandatory.)
- **OR / XOR in conclusion** (`A => B | C`): bonus. Needs a way to represent "B or C, undetermined which". It is what makes `B` and `C` undetermined in the subject's own example.
- **NOT in conclusion** (`E + F => !V`): needs to be allowed and sets `V` false.
- **Multiple rules with the same conclusion**: all edges point to the same fact node; the fact is true if **any** rule proves it (watch out for conflicts).
- **Index by conclusion**: backward chaining asks "which rules conclude X?", so the KB needs a map `fact -> list of rules concluding it`. This is the single most useful index.

### 5.3 Rules the inference must respect (from the subject)
- All facts false by default; only initial facts or rules make them true.
- **Undetermined** only when the ruleset is ambiguous (e.g. `A true`, `A => B|C` -> `B`, `C` undetermined).
- Must detect and report **contradictions** and **syntax errors**.
- Precedence (high to low): `( )`, `!`, `+`, `|`, `^`, `=>`, `<=>`. (Already implemented by the parser.)
- Must handle **cycles** (`A => B`, `B => A`), the engine needs a "currently visiting" guard.

---

## 6. Suggested build order for the KB

1. **File reader**: parse the whole file into `{ vector<rule ASTs>, set<char> initialFacts, vector<char> queries }`.
2. **Define the interfaces** in the empty headers (`IKnowledgeBase`, `IHypergraph`): add rule, add fact, get rules concluding X, get node for expression, set/get state.
3. **Hypergraph**: node (fact / AND / OR / XOR / NOT), hyperedge (premise node -> conclusion node), hash-consing so identical sub-expressions share one node. Implement in `HyperEdge.cpp` and `HyperGraphOps.cpp`.
4. **KnowledgeBaseBuilder**: walk each reduced AST and insert it into the hypergraph (split `<=>`, split `+` in conclusions, etc.).
5. **Inference engine** (backward chaining): `evaluate(node)` = initial fact? else OR over all edges concluding it of `evaluate(premise)`; with cycle guard and 3-valued logic.
6. **Error reporting**: contradictions, syntax errors.
7. **Bonuses** (optional): interactive fact changes, reasoning explanation (observer / `AuditLogger`), OR/XOR conclusions, `<=>`, `visualizer/main.py`.
8. `CacheManager` / `Serializer` are optional extras, the memoization of node states is the part that matters.

Remember the `docs/hypergraph.md` file is empty: write the design there as you go, it will help the defense.

---

## 7. Examples (the subject says undemonstrated features don't count)

Status: written as the 14 files in `tests/scenarios/` (section 10). The list below is what they cover.

One small file per feature, each with `=` and `?` lines:
- AND, OR, XOR, NOT in premises
- Parentheses
- Several rules with the same conclusion
- AND in conclusion
- Empty facts (`=`)
- Undetermined result (`A => B | C`, `=A`, `?BC`)
- `<=>` (and `<=> !C`)
- Cycle (`A => B`, `B => A`)
- Error cases: contradiction, syntax error, unknown character, unclosed parenthesis, chained `=>`

---

## 8. Build / run / test

- Build: `make` -> `build/expert_system` (flags: `-std=c++20 -Wall -Wextra -Werror -fsanitize=address`).
- Tests: `make test` (each `tests/test*.cpp` becomes its own executable, using the small `TestSuite.hpp`).
- Other targets: `clean`, `fclean`, `re`. Note `make run` takes no file argument yet.
- Add new `.cpp` files to `SRCS` in the Makefile.

---

## 9. Small issues spotted

- `HypergraphOps.cpp` vs `HyperGraphOps.cpp` naming mismatch in the Makefile comment.
- `main.cpp` has a large block of commented-out code and a hardcoded file path.
- `ASTVisitor` is only a printer, and `visit(AtomicNode&)` is not virtual. For evaluation/KB-building you will probably want a `switch` on `getType()` or a real visitor interface.
- Lexer throws `std::runtime_error` for unknown characters, while the rest uses custom exceptions (all get wrapped in `ParseError` with a line number by `parseLine`).
- Lexer accepts any uppercase letter via `std::isupper`, which matches the `A-Z` requirement.

---

## 10. Fake data to build the KB before the file reader exists

### Why
The teammate's file reader (`=` / `?` lines) is not finished, so the KB cannot be fed by the real program yet. We want to build and test the KB without waiting.

### What the teammate has
Only what is on `main`: the parser (`Parser::parseLine`, one AST per rule line) and `Reducer::reduce`. There is **no shared struct** for facts and queries to copy. His branch is not pushed (remote has only `main` and `hmoukit_test`).

### Decision: reuse the real parser, fake only facts and queries
- **Rules**: go through the real `Parser::parseLine` + `Reducer::reduce`, so the KB receives exactly the type the final program will produce (`std::unique_ptr<IASTNode>`, reduced). Nothing to adapt at merge time.
- **Facts / queries**: the only fake part. Plain containers (e.g. `std::set<std::string>`, `std::vector<std::string>`) kept in the test side, not in a shared header. Whoever writes the real `=` / `?` reader decides the final type, and the KB side changes one line.
- **Trade-off accepted**: KB tests depend on the parser. The parser has its own passing tests, so this is fine.
- **Merge risk to settle with the teammate**: (1) the struct shape, (2) ownership (`unique_ptr`), (3) who calls `Reducer::reduce` (suggestion: the reader, so the KB can assume reduced input).

### Scenario files (`tests/scenarios/`)
One file per scenario, in the **real input format** (so they also work with the final `./expert_system file.txt`): rules, `=facts`, `?queries`, then `#expect X=true|false|undetermined` lines (or `#expect error`). Lexer ignores `#...`, so the files stay valid input.

| Level | File | Tests |
|---|---|---|
| Easy | `01_simple_chain` | chain of rules |
| Easy | `02_and_or_premise` | AND, OR in premises |
| Easy | `03_not_xor` | NOT, XOR in premises |
| Medium | `04_parentheses` | grouping |
| Medium | `05_multiple_same_conclusion` | several rules, one conclusion |
| Medium | `06_and_conclusion` | `A => B + C` |
| Medium | `07_empty_facts` | bare `=`, negation of unknown fact |
| Medium | `08_biconditional` | `<=>` both directions |
| Complicated | `09_cycle` | circular rules |
| Complicated | `10_undetermined` | OR/XOR in conclusions |
| Complicated | `11_deep_mixed` | nested, every operator |
| Complicated | `12_shared_subexpressions` | `A + B` reused (one shared hypergraph node) |
| Error | `13_error_contradiction` | `A => B` and `A => !B` |
| Error | `14_error_syntax` | `A + => B` |

### Assumptions in the expected answers (to confirm with the team)
- `!C` is true when `C` is false by default (default-false rule from the subject). Used in `03` and `07`.
- `10`: `K => L | M` and `L => N` makes `N` undetermined.
- `14`: `A + => B` should fail in the parser (not run yet).

### Planned, not built yet
- **Runner** (`tests/testKb.cpp`, after the KB has code): loads a scenario, sends rule lines to the real `Parser` + `Reducer`, reads `=`, `?`, `#expect` with a small **throwaway** loader (delete when the real reader exists). Run one: pass a file path; run all: no argument. Prints PASS / FAIL per `#expect`.
- **Visualization**: a text dump (facts, nodes, edges) and a Graphviz `toDot()` output rendered with `dot -Tpng kb.dot -o kb.png`, selected by flags like `--dump` / `--dot`. `visualizer/main.py` stays unused unless a Python version is wanted.
- Open question: is Graphviz (`dot`) installed?
