<h1 align="center">Leaderboard — Binary Search Trees & Elo Ratings</h1>
<p align="center"><strong>A Java data-structures project combining ordered player records, recursive tree operations and competitive rating updates.</strong></p>
<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-17%2B-ED8B00?logo=openjdk&amp;logoColor=white" />
  <img alt="BST" src="https://img.shields.io/badge/Data%20Structure-Binary%20Search%20Tree-315E98" />
  <img alt="Elo" src="https://img.shields.io/badge/Rating-Elo-087E8B" />
</p>

## Overview

This project implements an in-memory competitive leaderboard in Java. Players have names and integer ratings; a custom binary search tree stores their records and supports insertion, deletion, lookup, minimum and maximum scores, and successor queries. A game simulation updates player ratings using the Elo expected-score formula.

The project demonstrates recursive algorithms, generics, object comparison, mutable-key management, custom iterators and algorithmic complexity. It is a data-structures coursework implementation rather than a deployed multiplayer service or production ranking database.

![Source-derived initial leaderboard tree and Elo adjustment curve](docs/leaderboard-analysis.svg)

*The tree reproduces the initial insertion order in the sample game. The highlighted node illustrates an ordering inconsistency in the current implementation. The curve is calculated from the Elo formula, before integer conversion.*

## Architecture

```mermaid
classDiagram
    class Player {
        -String name
        -int score
        +compareTo(Player) int
        +getScore() double
        +setScore(Integer)
    }
    class BSTNode~T~ {
        -T data
        -BSTNode left
        -BSTNode right
    }
    class Leaderboard {
        -BSTNode root
        -int size
        +addPlayer(Player) boolean
        +removePlayer(Player) boolean
        +lookup(String) Player
        +next(Player) Player
        +iterator() Iterator
    }
    class LeaderboardIterator {
        -BSTNode root
        -BSTNode currentNode
        +hasNext() boolean
        +next() Player
    }
    class Game {
        -Leaderboard scoreboard
        -int k
        +challenge(String, String, boolean)
        +challengeNext(String, boolean)
        +updateScores(Player, Player)
    }
    Game *-- Leaderboard
    Leaderboard *-- BSTNode
    BSTNode --> Player
    Leaderboard ..> LeaderboardIterator
    LeaderboardIterator --> BSTNode
```

| Source | Responsibility |
| --- | --- |
| [Player (1).java](Player%20%281%29.java) | Player identity, integer rating and comparison by score then name |
| [BSTNode.java](BSTNode.java) | Generic node holding a comparable value and child references |
| [Leaderboard.java](Leaderboard.java) | Tree operations, size tracking and printable representations |
| [LeaderboardIterator.java](LeaderboardIterator.java) | Intended ascending in-order traversal |
| [Game.java](Game.java) | Match challenges, Elo updates and sample game |
| [LeaderboardTester.java](LeaderboardTester.java) | Boolean test methods for core player and tree operations |

## Engineering details

### 1. Binary search tree and ordering

The intended total order is the tuple (score, name). The `Player.compareTo()` method compares integer ratings first and uses Java's lexicographic string comparison to break ties. The generic node stores references to its left and right subtrees.

For a correctly ordered BST, all keys in the left subtree compare smaller than the node and all keys in the right subtree compare larger. This invariant enables directed searches and in-order traversal.

The leaderboard exposes both a cached `size()` counter and a recursive `count()` method:

```math
N(v)=1+N(v_{\mathrm{left}})+N(v_{\mathrm{right}}),
\qquad N(\varnothing)=0
```

Insertion increments the stored size when a node is added; successful removal decrements it. The recursive count provides an independent way to inspect the number of reachable nodes.

**Current ordering issue:** insertion compares numeric scores only and sends equal scores to the right. Removal and successor search instead use `Player.compareTo()`, including the name tie-breaker. This difference can violate the intended ordering invariant. A same-name duplicate is only checked along the insertion path, not globally.

### 2. Lookup, removal and successor queries

Name lookup recursively searches both subtrees because the tree is not primarily ordered by name. Minimum and maximum operations follow the leftmost and rightmost branches.

Deletion uses the standard three BST cases:

```mermaid
flowchart TD
    A["Locate node using compareTo"] --> B{"Children?"}
    B -->|None| C["Return null"]
    B -->|One| D["Return the existing child"]
    B -->|Two| E["Find in-order successor"]
    E --> F["Create replacement with successor data"]
    F --> G["Remove successor from right subtree"]
    C --> H["Return updated subtree root"]
    D --> H
    G --> H
```

The two-child case calls the public successor search and replaces the removed node with the next larger player. Successor lookup follows a directed root-to-leaf search, retaining the smallest candidate greater than the requested player. These operations depend on consistent ordering.

The custom iterator starts at the leftmost node, then finds the next node by moving to the leftmost node of a right subtree or searching from the root for a successor ancestor. It does not allocate an explicit traversal stack.

## Elo-style rating updates

A newly created player defaults to rating 1500. The default game uses winning score 1, losing score 0 and K = 30. The alternate constructor allows those three values to be configured.

For ratings R_A and R_B, the expected score for A is:

```math
E_A=\frac{1}{1+10^{(R_B-R_A)/400}}
```

After a match, each rating is updated using its actual result S:

```math
R'_A=R_A+K(S_A-E_A)
```

Both expected scores are computed before either rating changes. With the default binary win/loss configuration, a lower-rated player's victory produces a larger adjustment than a higher-rated player's expected win.

### Reproduced rating examples

| Winner before | Loser before | Winner expected score | Winner after | Loser after |
| ---: | ---: | ---: | ---: | ---: |
| 1400 | 1600 | 0.240253 | 1422 | 1577 |
| 1500 | 1500 | 0.500000 | 1515 | 1485 |
| 1600 | 1400 | 0.759747 | 1607 | 1392 |

These values are independently calculated from the exact formula and Java's integer conversion semantics. The implementation casts updated ratings to `int`, truncating toward zero rather than rounding to the nearest integer. Consequently, the sum of stored ratings is not always conserved, even though the unrounded default Elo adjustments cancel.

### Maintaining tree order when ratings change

A player's score is a mutable component of the ordering key. Updating it while the player is still in the tree can leave the record in the wrong subtree. The challenge workflow addresses this by removing both players before rating updates and reinserting them afterward.

```mermaid
sequenceDiagram
    actor User
    participant G as Game
    participant L as Leaderboard
    participant P as Player records
    User->>G: Challenge and supply win/loss
    G->>L: Lookup both players or next player
    G->>L: Remove player A
    G->>L: Remove player B
    G->>P: Compute expected scores and update ratings
    G->>L: Reinsert player A
    G->>L: Reinsert player B
```

The remove-update-reinsert pattern is an important design choice, but the current helper does not verify that removal or reinsertion succeeded. The ordering issue described above can therefore affect the integrity of this workflow.

## Complexity analysis

Let n denote the number of nodes and h the height of the tree. The following bounds describe the intended tree operations on a valid BST; they do not imply that the current iterator always completes.

| Operation | Time | Auxiliary space |
| --- | --- | --- |
| Cached size | O(1) | O(1) |
| Recursive count | O(n) | O(h) |
| Lookup by name | O(n) worst case | O(h) |
| Insert | O(h) | O(h) |
| Remove | O(h) | O(h) |
| Minimum / maximum | O(h) | O(h) |
| Successor | O(h) | O(h) |
| Iterator advance | O(h) worst case | O(1) |
| Intended full iteration | O(nh) upper bound | O(1) iterator state |
| Elo calculation | O(1) | O(1) |
| Challenge by name | O(n + h) | O(h) |

This is an unbalanced BST. If its height is logarithmic, directed operations take O(log n) time. Sorted or unfavorable insertion orders can produce height O(n), making these operations linear. The custom iterator repeatedly searches from the root, so its worst-case intended traversal cost is quadratic on a skewed tree. String-comparison costs are treated as bounded in the table. The tree itself uses O(n) storage.

## Verification and known edge cases

The checked-in tester has five public test groups covering 17 individual test methods:

| Test group | Cases |
| --- | ---: |
| Player comparison | 3 |
| Name lookup | 4 |
| Insertion | 3 |
| Removal | 4 |
| Successor search | 3 |

These are source-inspected test counts, not a claim that the suite passes. The original Java classes were not compiled or executed for this documentation.

### Reproduced initial-game ordering issue

The sample in `Game.main()` inserts six players in this order: William (1400), Jing (1300), Hobbes (1500), Caleb (1400), Ina (1600), and Michelle (1500).

Because equal scores go right during insertion, Caleb is placed in William's right subtree, despite Caleb comparing smaller than William by name. Independently reproducing the current insertion and iterator logic yields the sequence:

```text
Jing → William → Caleb → William → Caleb → ...
```

This is a source-derived trace, not actual Java console output. It demonstrates why the sample game can cycle during leaderboard formatting. There is a separate exhaustion issue: `hasNext()` stays true whenever the original root is non-null, even after the current node becomes null. In a traversal that reaches exhaustion, another `next()` can dereference null instead of throwing the intended `NoSuchElementException`.

Further limitations include:

- `challengeNext()` calls the successor function before checking whether the initial name lookup returned null.
- Direct score mutations outside the remove-update-reinsert workflow can invalidate the tree.
- There is no self-challenge guard, durable storage, balancing mechanism or explicit iterator test in the supplied tester.
- The public Player class is stored under a filename that does not match the Java class name.

## Run locally

Use a JDK supporting pattern matching for `instanceof`; JDK 17 is recommended. No external libraries are required.

```bash
git clone https://github.com/sagoyal22/Leaderboard.git
cd Leaderboard
```

The checked-in `Player (1).java` must be named `Player.java` for compilation. In a local working copy, rename it before building:

```bash
mv "Player (1).java" Player.java
javac *.java
java LeaderboardTester
```

On Windows PowerShell, use `Rename-Item "Player (1).java" "Player.java"` instead of `mv`.

The sample game entry point is `java Game`. Resolve the ordering and iterator defects above before expecting it to complete reliably; the supplied sample may loop while printing its first leaderboard. The test runner exercises its five groups and prints PASS when a group returns true, but it does not provide complete regression coverage.

## Future improvements

- Use the same composite comparator for every ordered operation and enforce unique player identity separately.
- Correct iterator exhaustion and use a stack-based in-order traversal for O(n) traversal time.
- Add equal-score, duplicate-name, iterator, match-update and self-challenge tests.
- Use an AVL or red-black tree for predictable logarithmic operations.
- Consider a name-to-player hash index for efficient name lookup and a rank policy for tied ratings.
- Make rating updates transactional with respect to tree membership and define a consistent rounding policy.

## Skills demonstrated

Java · Generics · Binary search trees · Recursion · Custom iterators · Comparable · Elo rating mathematics · Algorithmic complexity · Test design

Developed as a data-structures project by [Saniya Goyal](https://github.com/sagoyal22).
