<div align="center">

# 📅 TaskScheduler

**A first-year Java project — a menu-driven task scheduler built entirely on custom data structures: hash table, doubly linked list, undo stack, quicksort and merge sort. No built-in collections for the core logic.**

![Java](https://img.shields.io/badge/Java-OOP%20%2B%20Data%20Structures-orange?logo=openjdk&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-IntelliJ%20IDEA-000000?logo=intellijidea&logoColor=white)
![Storage](https://img.shields.io/badge/Persistence-CSV-teal)
![Team](https://img.shields.io/badge/Team-4%20members-blue)

</div>

---

## 🎬 Demo (52 seconds — real run)

![TaskScheduler demo](demo/taskscheduler-demo.gif)

> 📥 Watch the full video: [`demo/taskscheduler-demo.mp4`](demo/taskscheduler-demo.mp4)

---

## 🖼️ The project in IntelliJ IDEA

![Project in IntelliJ](screenshots/project-in-ide.png)

---

## ✨ What it does

| Menu option | Feature |
|---|---|
| **1. Create Task** | Add tasks with name, deadline, exact time, and priority (1-HIGH / 2-LOW) — duplicate names are rejected |
| **2. Delete Task** | Remove a task by name from both the hash table and the linked list |
| **3. Display** | Show all tasks in insertion order |
| **4. Search task** | O(1) average lookup by task name using the hash table |
| **5. Update details** | Update deadline, exact time, or priority of any task |
| **6. Sort by deadline** | **Merge sort** — earliest deadline first |
| **7. Sort by priority** | **Quick sort** — high priority tasks first |
| **8. Show by date** | Filter tasks for one specific date |
| **9. Save to file** | Persist everything to `data/tasks.csv` |
| **10. Undo** | Undo the last create/delete/update with a custom stack |
| **11. Exit** | Auto-saves before quitting |

On startup it **loads all tasks back** from the CSV file — the scheduler remembers your data between runs.

## 🧱 The data structures (built from scratch)

| Structure | Where | Why |
|---|---|---|
| **Hash Table** (separate chaining via DLL nodes) | `datastructures/hashtable/HashTable.java` | O(1) search, delete and duplicate-name checks by task name |
| **Doubly Linked List** | `datastructures/linkedlist/DoublyLinkedList.java` | Keeps tasks in insertion order; cheap delete when the hash table gives the node |
| **Undo Stack** (`UndoAction` snapshots) | `datastructures/stack/UndoStack.java` | Stores before/after task copies so create, delete *and* update can all be undone |
| **Quick Sort** | `datastructures/sorting/SortByPriorityUsingQuickSort.java` | Fast in-place sort of priority values |
| **Merge Sort** | `datastructures/sorting/SortByDeadlineUsingMergeSort.java` | Stable sort — tasks with equal deadlines keep their order |

Persistence (`filehandling/FileStorage.java`) serializes the list to `data/tasks.csv` (`ID,Task,deadline,TaskTime,Priority,Completed`) and rebuilds both the list and the hash table on the next run.

## 🚀 How to run

### In IntelliJ IDEA
1. Clone the repo and open the folder in IntelliJ (**File → Open**)
2. Wait for indexing, then run `src/taskscheduler/Main.java` ▶️

### From the terminal
```bash
git clone https://github.com/0xbhavesh404dev/TaskScheduler.git
cd TaskScheduler
javac -d out $(find src -name "*.java")
java -cp out taskscheduler.Main
```

> 💡 **Tip:** `input.txt` in the repo contains sample input — run `java -cp out taskscheduler.Main < input.txt` to see the scheduler work without typing everything.

Tasks are stored in `data/tasks.csv` and reloaded automatically on the next run.

## 😅 Challenges we faced (and how we fixed them)

### 1. `Scanner.nextInt()` left a hanging newline
The classic beginner trap. After reading a number with `sc.nextInt()`, the next `sc.nextLine()` returned an empty string, so task names came out blank.
**Fix:** consume the leftover newline with an extra `sc.nextLine()` right after every `nextInt()` — you can see `sc.nextInt(); sc.nextLine();` pairs all over `Main.java`.

### 2. Every task landed in the same hash bucket
With our initial capacity and hash coefficient, most keys collided into one index — search was silently degrading to a linear scan and we didn't notice at first.
**Fix:** we reduced the capacity and tuned the hash coefficient (`git log`: *"reduced capacity and hash coefficient in hashtable"*), then added debug prints (`index of key in hashtable: X`) to verify keys actually spread across buckets.

### 3. Sorting a linked list is not like sorting an array
`Collections.sort` doesn't exist for our custom DLL, and merge/quick sort need random access.
**Fix:** added `getTasksArray()` to copy the list into a plain array, sort that with merge sort (deadline) or quick sort (priority), and worked with the sorted array for display.

### 4. Dates as strings broke sorting
Sorting deadline strings alphabetically put `2026-04-01` before `2026-03-30` — wrong order.
**Fix:** parse with `LocalDateTime` and `DateTimeFormatter("yyyy-MM-dd HH:mm")`, sort by the actual date value, and format back for display (`getFormattedDeadline`). Invalid input is caught with try/catch and a friendly *"Invalid date/time format"* message.

### 5. Undo kept undoing the undo
Our first undo pushed the restore action itself onto the stack, so pressing undo twice bounced the same task back and forth.
**Fix:** introduced an `isUndoInProgress` flag in `TaskManager` — while an undo is being applied, new undo actions are not pushed. Each `UndoAction` stores **before/after snapshots** so create, delete and update are all reversible.

### 6. Deleted tasks left broken references
Deleting from the linked list but not the hash table (or the other way round) caused ghosts — tasks that appeared in search but not in display.
**Fix:** every delete goes through one path: find the DLL node via the hash table → unlink from both structures → push the undo snapshot.

### 7. File loading produced duplicate IDs
After several save/load cycles, IDs restarted and collided.
**Fix:** the CSV stores the ID column and `FileStorage.loadDLLFromFile` tracks the max ID so new tasks continue from the highest existing one.

## 📖 What we learned

- **Why data structures matter** — the hash table turned search from O(n) to O(1) average; the difference is noticeable once you have 20+ tasks
- **Choosing the right sort** — merge sort for stability on deadlines, quick sort for speed on priorities
- **Real OOP design** — packages (`taskscheduler`, `datastructures`, `filehandling`), separating UI (`Main`) from logic (`TaskManager`) and storage (`FileStorage`)
- **Defensive input handling** — try/catch on date parsing, duplicate-name checks, priority validation
- **Git as a team** — feature branches, pull requests, merge conflicts and code review across 4 people and 60+ commits

## 📁 Project structure

```
TaskScheduler/
├── src/taskscheduler/
│   ├── Main.java                    # menu + user input
│   ├── TaskManager.java             # core logic (create/delete/update/sort/undo)
│   ├── Task.java                    # task model (name, deadline, time, priority)
│   ├── datastructures/
│   │   ├── hashtable/HashTable.java # O(1) lookup by name
│   │   ├── linkedlist/DoublyLinkedList.java
│   │   ├── sorting/SortByDeadlineUsingMergeSort.java
│   │   ├── sorting/SortByPriorityUsingQuickSort.java
│   │   └── stack/UndoStack.java + UndoAction.java
│   └── filehandling/FileStorage.java # CSV save/load
├── data/tasks.csv                   # saved tasks
├── input.txt                        # sample input for piping
└── demo/ + screenshots/             # demo video & IDE screenshot
```

---

<div align="center">

**A 1st-year team project** 🤝 — built with [yusufshereef](https://github.com/yusufshereef), [the7suf](https://github.com/the7suf) and [mpruthvisagar-crypto](https://github.com/mpruthvisagar-crypto).

</div>
