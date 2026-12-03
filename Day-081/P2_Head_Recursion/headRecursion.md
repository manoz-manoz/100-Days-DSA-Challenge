# Head Recursion

## 1. What is Head Recursion?

Head Recursion is a type of recursion in which the **recursive function call happens before the main processing statements** inside the function.

In simple words:
- The function calls itself first.
- It keeps making recursive calls until the base condition is reached.
- After reaching the base condition, the function starts executing the remaining statements.
- Processing happens while the recursive calls return.

**Key Point:** The recursive call is the first major operation, before processing the current input.

## 2. Basic Structure

```java
function headRecursion(n)
{
    if(n == 0)
        return;

    headRecursion(n - 1);

    print(n);
}
```

Notice the order:

1. Check base condition.
2. Call the function recursively.
3. Process or print the current value.

The processing happens after the recursive call returns.

## 3. Example: Print Numbers from 1 to N

**Problem:** Print numbers from 1 to 5 using Head Recursion.

### Java Code

```java
public class Main
{
    static void printNumbers(int n)
    {
        if(n == 0)
            return;

        printNumbers(n - 1);

        System.out.println(n);
    }

    public static void main(String[] args)
    {
        printNumbers(5);
    }
}
```

**Output:**

```text
1
2
3
4
5
```

## 4. Understanding the Recursive Calls

When we call:

```java
printNumbers(5);
```

The function keeps calling itself before printing anything.

### Phase 1: Recursive Calls (Going Down)

```text
printNumbers(5)
    |
printNumbers(4)
    |
printNumbers(3)
    |
printNumbers(2)
    |
printNumbers(1)
    |
printNumbers(0)
```

At `printNumbers(0)`, the base condition becomes true and the function returns.

No number has been printed yet.

### Phase 2: Returning (Coming Up)

Now the suspended function calls resume.

```text
printNumbers(0) → return

printNumbers(1) → print 1
printNumbers(2) → print 2
printNumbers(3) → print 3
printNumbers(4) → print 4
printNumbers(5) → print 5
```

**Final Output:**

```text
1 2 3 4 5
```

## 5. Recursion Tree

```text
                print(5)
                   |
                print(4)
                   |
                print(3)
                   |
                print(2)
                   |
                print(1)
                   |
                print(0)
                   |
                 RETURN
                   |
                 print 1
                   |
                 print 2
                   |
                 print 3
                   |
                 print 4
                   |
                 print 5
```

## 6. Stack Memory (Call Stack)

Every recursive function call creates a new stack frame.

Each frame maintains its own local variables and execution state.

During recursive calls:

```text
TOP
 ┌───────────────┐
 │ n = 0         │
 ├───────────────┤
 │ n = 1         │
 ├───────────────┤
 │ n = 2         │
 ├───────────────┤
 │ n = 3         │
 ├───────────────┤
 │ n = 4         │
 ├───────────────┤
 │ n = 5         │
 └───────────────┘
BOTTOM
```

When `n = 0` returns, its stack frame is removed.

Then `n = 1` resumes, prints 1 and returns.

This continues until all stack frames are removed.

**Important:** Recursion uses the call stack. Each function call waits for its recursive call to complete before executing the statements that follow it.

## 7. Head Recursion vs Tail Recursion

### Head Recursion

```java
function head(n)
{
    if(n == 0)
        return;

    head(n - 1);

    print(n);
}
```

- Recursive call happens before processing.
- Processing happens during returning.
- Output for `n = 5`: 1 2 3 4 5.

### Tail Recursion

```java
function tail(n)
{
    if(n == 0)
        return;

    print(n);

    tail(n - 1);
}
```

- Processing happens before the recursive call.
- Recursive call is the last operation.
- Output for `n = 5`: 5 4 3 2 1.

## 8. Time and Space Complexity

For printing numbers from 1 to N:

**Time Complexity:** O(n)

There are N recursive function calls.

**Auxiliary Space Complexity:** O(n)

There are N active recursive stack frames at maximum.

## 9. Common Mistakes

1. Thinking that statements after the recursive call execute immediately.
2. Confusing recursive calls with the returning phase.
3. Forgetting the base condition.
4. Assuming head recursion always prints in ascending order. The output depends on the processing statements.
5. Ignoring call stack memory consumption.

## 10. Applications of Head Recursion

- Printing numbers in ascending order.
- Reversing the order of processing.
- Recursive traversal problems.
- Processing data after recursive calls return.
- Some recursive tree and divide-and-conquer algorithms.

## 11. Interview Explanation

"Head recursion is a recursion technique in which the recursive call occurs before the processing statements. The function keeps calling itself until the base condition is reached. Once the base condition returns, the suspended function calls resume and execute their remaining statements in reverse order of the calls."

**Remember:**

- Head Recursion → Recursive Call First → Processing While Returning.
- Tail Recursion → Processing First → Recursive Call Last.