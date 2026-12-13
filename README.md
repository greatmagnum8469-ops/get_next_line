*This project has been created as part of the 42 curriculum by hzheng2.*

# get_next_line

## Description

**get_next_line** is a C programming project in the 42 curriculum that challenges students to implement a function capable of reading and returning a single line from a file descriptor (`fd`) on each consecutive call, until the end of the file (EOF) is reached or an error occurs.

```c
char	*get_next_line(int fd);
```

Each returned string ends with the terminating newline character (`\n`), except when the end of the file is reached and the file does not end with a newline. When there is nothing left to read or an error occurs, the function returns `NULL`.

### Project Goals & Overview
* **Static Variables**: Persist unread leftover data across consecutive function calls using static storage duration in C.
* **Low-Level Buffered File I/O**: Interface directly with the POSIX `read()` system call while supporting arbitrary buffer sizes (`BUFFER_SIZE`), standard input (`stdin`), and regular files.
* **Strict Memory Management**: Allocate and free dynamic heap memory cleanly across all edge cases (empty files, missing trailing newlines, invalid file descriptors, `read()` errors, and `malloc()` failures) with zero leaks and full compliance with the 42 Norm.
* **Multiple File Descriptors (Bonus)**: Manage independent reading states for multiple open file descriptors simultaneously using a single static variable.

---

## Algorithm and Data Structure

### Data Structure Design
To retain buffered chunks across calls without repeatedly reallocating strings, this implementation combines a **singly linked list** (`struct s_list`) with a **static array of list heads** indexed directly by file descriptor (`static struct s_list *head[MAX_FD];`):

```c
struct s_list
{
	char			*data;
	int				len;
	int				idx_nl;
	struct s_list	*next;
};
```

* **`data`**: Heap-allocated buffer of `BUFFER_SIZE + 1` bytes holding the raw chunk read from `fd`.
* **`len`**: Cached byte count stored in `data`, eliminating redundant `strlen` scans.
* **`idx_nl`**: Cached index of the first `\n` inside `data` (or `-1` if none exists), enabling instant line-boundary detection.
* **`next`**: Pointer to the next buffered chunk for the same file descriptor.
* **`head[MAX_FD]`**: Direct-indexed static array (`MAX_FD = 1024`) providing `O(1)` lookup for each file descriptor, seamlessly supporting both mandatory (single `fd`) and bonus (multiple `fd`) requirements with a single static variable.

### Step-by-Step Execution Flow
Each call to `get_next_line(int fd)` validates `fd` and `BUFFER_SIZE`, then executes a three-stage pipeline:

1. **Buffered Reading (`set_head` & `new_node`)**
   * Checks whether `head[fd]` already holds a node containing `\n` (`idx_nl != -1`). If so, no `read()` call is needed.
   * Otherwise, allocates new nodes and calls `read(fd, node->data, BUFFER_SIZE)` in a loop, appending each chunk to the tail of `head[fd]` until `\n` is found (`idx_nl >= 0`), EOF (`0`) is reached, or a read error (`-1`) occurs.
   * On a read error (`len < 0`), `reset_head` is called immediately to free all previously buffered nodes for that `fd` and prevent stale data or memory leaks.

2. **Exact Line Assembly (`get_len_untill_nl`, `read_head`, & `place_ans`)**
   * Traverses `head[fd]` to compute the exact byte length of the line: summing `node->len` for every node before the newline, plus `node->idx_nl + 1` to include `\n` if present.
   * Performs a single `malloc(len + 1)` for the exact required length, copies characters sequentially from each node using `place_ans`, appends `\n` (if found), and null-terminates the string.

3. **Cleanup & In-Place Shifting (`reset_head` & `shift_node_data`)**
   * Frees all fully consumed nodes preceding the newline node.
   * If leftover bytes remain after `\n` in the final node, `shift_node_data` shifts them in-place to the start of `data` and recalculates `len` and `idx_nl` via `findchar_in_str`.
   * If no leftover bytes remain (or EOF was reached), the node and its buffer are freed and `head[fd]` is reset to `NULL`.

### Justification of the Selected Algorithm
* **`O(N)` Time Complexity vs. `O(N^2)`**: A naive approach using `strjoin` on every `read()` call repeatedly allocates, copies, and frees an ever-growing string. On long lines with a small `BUFFER_SIZE` (such as `BUFFER_SIZE = 1`), this degrades to `O(N^2)` time complexity and causes heavy heap fragmentation. Appending fixed chunks to a linked list takes `O(1)` per chunk and performs **only one exact allocation per returned line**, maintaining `O(N)` overall time complexity.
* **Safe Handling of Extreme `BUFFER_SIZE` Values**: Because buffers are allocated dynamically on the heap rather than as stack arrays, the function handles extreme sizes (from `BUFFER_SIZE = 1` up to `BUFFER_SIZE = 10000000`) without risking stack overflow.
* **Zero Extra Allocations for Leftovers**: Shifting unread bytes in-place inside the remaining node (`shift_node_data`) avoids allocating a new leftover string on every newline split.
* **Unified Multi-FD Support**: Indexing a single static pointer array (`head[MAX_FD]`) keeps descriptor lookup at `O(1)` without requiring an extra outer linked list to search for matching file descriptors.

---

## Instructions

### Project Files
* **Mandatory**: `get_next_line.c`, `get_next_line_utils.c`, `get_next_line.h`
* **Bonus**: `get_next_line_bonus.c`, `get_next_line_utils_bonus.c`, `get_next_line_bonus.h`

### Compilation
`get_next_line` is a library function without a `Makefile` or standalone executable. Compile the source files directly with your own `main.c`, optionally specifying `-D BUFFER_SIZE=<n>` (defaults to `42` if omitted):

**Mandatory:**
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o gnl
```

**Bonus (Multiple File Descriptors):**
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line_bonus.c get_next_line_utils_bonus.c -o gnl_bonus
```

**Compiling with AddressSanitizer (for leak and memory error checking):**
```bash
cc -Wall -Wextra -Werror -g -fsanitize=address -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o gnl
```

### Usage & Execution Example
Create a `main.c` file:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("test.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line != NULL)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

Create a test file and run the compiled binary:
```bash
printf "Hello 42\nSecond line\nLast line without newline" > test.txt
./gnl
```

To read from standard input (`stdin`), pass file descriptor `0` to `get_next_line(0)` and press `Ctrl + D` to send EOF.

---

## Resources

### References
* **Linux Manual Pages**: `read(2)`, `open(2)`, `close(2)`, `malloc(3)`, `free(3)`
* **GNU C Reference Manual**: Storage Class Specifiers (`static` variables and lifetime)
* **Valgrind Documentation**: Memory leak and invalid read/write detection (`valgrind --leak-check=full`)
* **Tripouille/gnlTester**: Community test suite covering mandatory, bonus, multiple `fd`, `stdin`, and extreme `BUFFER_SIZE` edge cases

### AI Usage
AI assistance (Gemini) was used as a learning and debugging aid during this project for the following specific tasks:
* **Debugging & Edge-Case Analysis**: Diagnosing an off-by-one heap buffer overflow in `get_len_untill_nl` (missing `+ 1` for `\n`) and a `NULL`-pointer dereference (`SIGSEGV`) in `read_head` when reading files that do not end with a trailing newline.
* **Memory Safety & 42 Norm Compliance**: Reviewing `malloc` failure cleanup paths in `new_node` to prevent memory leaks and fixing formatting issues to pass Norminette.
* **Testing & Documentation**: Learning how to write a test `main.c` compiled with `-fsanitize=address` and drafting the structure of this `README.md`.