# Tail Recursion

## 1. What is Tail Recursion?

Tail Recursion is a type of recursion in which the **recursive function call is the last operation performed by the function**.

In simple words:
- The function performs its processing first.
- Then it calls itself recursively.
- Nothing remains to be executed after the recursive call returns.
- The function continues until the base condition is reached.

**Key Point:** The recursive call is the last executable operation in the function.

## 2. Basic Structure

```java
function tailRecursion(n)
{
    if(n == 0)
        return;

    print(n);

    tailRecursion(n - 1);
}
```

Notice the order:

1. Check the base condition.
2. Process the current value.
3. Call the function recursively.
4. Nothing is executed after the recursive call.

## 3. Example: Print Numbers from N to 1

**Problem:** Print numbers from 5 to 1 using Tail Recursion.

### Java Code

```java
public class Main
{
    static void printNumbers(int n)
    {
        if(n == 0)
            return;

        System.out.println(n);

        printNumbers(n - 1);
    }

    public static void main(String[] args)
    {
        printNumbers(5);
    }
}
```

**Output:**

```text
5
4
3
2
1
```

## 4. Understanding Recursive Calls

When we call:

```java
printNumbers(5);
```

### Phase 1: Processing and Recursive Calls

Unlike head recursion, processing happens before making the next recursive call.

```text
printNumbers(5) → Print 5
       |
printNumbers(4) → Print 4
       |
printNumbers(3) → Print 3
       |
printNumbers(2) → Print 2
       |
printNumbers(1) → Print 1
       |
printNumbers(0) → Base condition
```

Output is produced while going down.

### Phase 2: Returning

When `printNumbers(0)` returns:

- `printNumbers(1)` returns.
- `printNumbers(2)` returns.
- `printNumbers(3)` returns.
- `printNumbers(4)` returns.
- `printNumbers(5)` returns.

No additional processing happens during returning.

## 5. Recursion Flow

```text
             printNumbers(5)
                    |
                 Print 5
                    |
             printNumbers(4)
                    |
                 Print 4
                    |
             printNumbers(3)
                    |
                 Print 3
                    |
             printNumbers(2)
                    |
                 Print 2
                    |
             printNumbers(1)
                    |
                 Print 1
                    |
             printNumbers(0)
                    |
                  RETURN
```

## 6. Stack Memory (Call Stack)

Every recursive function call creates a new stack frame.

For the example:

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

When the base condition is reached, the function calls return one by one.

**Important:** Tail recursion does not automatically mean that Java uses constant stack space. Java does not guarantee tail-call optimization.

## 7. Tail Recursion vs Head Recursion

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

Execution:
- Recursive call first.
- Processing during returning.
- Output: `1 2 3 4 5`.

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

Execution:
- Processing first.
- Recursive call last.
- Output: `5 4 3 2 1`.

## 8. Time and Space Complexity

For printing numbers from N to 1:

**Time Complexity:** O(n)

There are N recursive calls.

**Auxiliary Space Complexity:** O(n) in Java because each recursive call occupies a stack frame.

**Important distinction:**

In languages or compilers that support Tail Call Optimization (TCO), a tail-recursive function may execute using O(1) stack space.

Java does not guarantee TCO.

## 9. Common Mistakes

1. Thinking tail recursion automatically uses O(1) space.
2. Forgetting that the recursive call must be the last operation.
3. Placing additional processing after the recursive call.
4. Confusing tail recursion with iteration.
5. Forgetting the base condition.

## 10. Applications of Tail Recursion

- Printing numbers in descending order.
- Calculating factorial using an accumulator.
- Calculating sums using an accumulator.
- Recursive algorithms that carry their result forward.
- Functional programming.

## 11. Interview Explanation

"Tail recursion is a type of recursion where the recursive function call is the last operation performed by the function. All processing happens before the recursive call, and nothing remains to be executed after it returns. Tail Call Optimization can eliminate additional stack frames in languages that support it, but Java does not guarantee this optimization."

**Remember:**

- Head Recursion → Recursive Call First → Processing While Returning.
- Tail Recursion → Processing First → Recursive Call Last.