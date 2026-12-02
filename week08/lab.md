# SE2009: Data Structures – Lab 08: Queues (FIFO) – Payment Line Simulation

## 📌 Course & Assignment Information

* **Course:** SE2009 (Data Structures)
* **Lab Session:** Lab 08 – Queue Data Structure (Array-Based FIFO & Real-World Payment Line)
* **Central Announcement Repo:** [https://github.com/se2009-26/assignments](https://github.com/se2009-26/assignments)
* **Submission Platform:** **DYS (Ders Yönetim Sistemi)**  
  *(All lab reports must be submitted directly via the University DYS platform.)*
* **Submission Deliverable:** Microsoft Word document (`.docx`) with your accessible OneDrive sharing link included at the top.
* **File Naming Convention:** `studentNo_surname_name_SE2009_Lab08.docx`
* **Difficulty Level:** Beginner (FIFO Operations, Overflow/Underflow Handling, Array-Based Queue)

> [!IMPORTANT]
> **Submission & Delivery Policy:**  
> Compile and test all tasks on your machine, verify that your program matches the expected outputs, take required terminal screenshots, and submit your final Microsoft Word report (`.docx`) to the **DYS (Ders Yönetim Sistemi)** portal. Make sure your OneDrive share link is active and readable. **Do not push your report to GitHub directly.**

---

# 👨‍🏫 PART 1: Instructor-Led Core Application

A **queue** is a widely used linear, non-primitive data structure that models real-world scenarios where data must be processed in the **same order in which it arrives** (**FIFO – First In, First Out**).

**Real-World Example:** People waiting in line for payment at a checkout counter — the first person to join the line is the first person to pay and leave.

```text
===================================================================================
                     QUEUE DATA STRUCTURE (FIFO MODEL)
                    Real-World Example: Payment Checkout Line
===================================================================================

  dequeue() <---  +-----+  +-----+  +-----+  <--- enqueue(104)
  (Pays & leaves) | 101 |  | 102 |  | 103 |       (Joins the line)
                  +-----+  +-----+  +-----+
                   FRONT             REAR
                  (Index 0)        (Index 2)

Key Rules:
• Empty Queue: front == -1 (and rear == -1)
• Full Queue:  rear == MAX - 1
• Insertions (enqueue) happen ONLY at the REAR.
• Removals   (dequeue) happen ONLY at the FRONT.
===================================================================================
```

---

### 📌 Core Concept: Queue Setup, Overflow Check & `enqueue`

In an array-based queue, we store waiting customer IDs in a fixed-size array and track the first customer (`front`) and the last customer (`rear`).

```c
#include <stdio.h>

#define MAX 5

typedef struct {
    int customers[MAX];
    int front;
    int rear;
} Queue;

// Initialize queue as empty
void initQueue(Queue *q) {
    q->front = -1;
    q->rear = -1;
}

// Check if queue is empty
int isEmpty(const Queue *q) {
    return q->front == -1;
}

// Check if queue is full
int isFull(const Queue *q) {
    return q->rear == MAX - 1;
}

// Add a customer to the rear of the payment line
void enqueue(Queue *q, int customerId) {
    if (isFull(q)) {
        printf("[Error] Queue Overflow! Payment line is full. Customer %d cannot join.\n", customerId);
        return;
    }
    if (isEmpty(q)) {
        q->front = 0;
    }
    q->rear++;
    q->customers[q->rear] = customerId;
    printf("Customer %d joined the line (front = %d, rear = %d)\n", customerId, q->front, q->rear);
}

// Print all customers currently waiting from front to rear
void printQueue(const Queue *q) {
    if (isEmpty(q)) {
        printf("Payment line is EMPTY.\n");
        return;
    }
    printf("Payment Line (FRONT -> REAR): ");
    for (int i = q->front; i <= q->rear; i++) {
        printf("[%d] ", q->customers[i]);
    }
    printf("\n");
}

int main(void) {
    Queue line;
    initQueue(&line);

    printf("=== Instructor Demo: Payment Queue Basics ===\n\n");
    enqueue(&line, 101);
    enqueue(&line, 102);
    enqueue(&line, 103);
    printQueue(&line);

    enqueue(&line, 104);
    enqueue(&line, 105);
    enqueue(&line, 106); // Triggers Queue Overflow (MAX = 5)
    printQueue(&line);

    return 0;
}
```

#### 🖥️ Expected Output (Part 1):
```text
=== Instructor Demo: Payment Queue Basics ===

Customer 101 joined the line (front = 0, rear = 0)
Customer 102 joined the line (front = 0, rear = 1)
Customer 103 joined the line (front = 0, rear = 2)
Payment Line (FRONT -> REAR): [101] [102] [103] 
Customer 104 joined the line (front = 0, rear = 3)
Customer 105 joined the line (front = 0, rear = 4)
[Error] Queue Overflow! Payment line is full. Customer 106 cannot join.
Payment Line (FRONT -> REAR): [101] [102] [103] [104] [105] 
```

---

# 💻 PART 2: Student Hands-on Lab Tasks

Complete all three tasks in your Microsoft Word report and submit via **DYS (Ders Yönetim Sistemi)**.

---

### Task 1: Conceptual & FIFO Tracing Questions

Answer the following questions clearly:

1. **Real-World Modeling (FIFO vs. LIFO):**
   * Why is a **Queue (FIFO)** used instead of a **Stack (LIFO)** to model people waiting in line for payment? Give one additional real-world example of a queue.
2. **Initialization & Boundary Conditions:**
   * Why are `front` and `rear` initialized to `-1` in an empty array-based queue?
   * Briefly explain what **Queue Overflow** and **Queue Underflow** mean.
3. **FIFO Operation Tracing:**
   * Starting with an empty queue (`MAX = 5`), trace the contents of the queue (`FRONT -> REAR`) and the values of `front` and `rear` after every step:
     ```text
     enqueue(101) -> enqueue(102) -> dequeue() -> enqueue(103) -> peek()
     ```

---

### Task 2: Complete the Array-Based Queue (`dequeue` & `peek`)

Using the instructor's `Queue` structure from Part 1, implement the two remaining core operations:

```c
// Function prototypes to implement:
int dequeue(Queue *q);
int peek(const Queue *q);
```

#### Requirements:
1. **`dequeue(Queue *q)`:**
   * If the queue is empty, print `[Error] Queue Underflow! Payment line is empty.` and return `-1`.
   * Otherwise, save `q->customers[q->front]`, increment `q->front`, and if `q->front > q->rear` (meaning the last customer just left), reset both `q->front = -1` and `q->rear = -1`. Return the served customer ID.
2. **`peek(const Queue *q)`:**
   * If the queue is empty, print `[Error] Payment line is empty! No customer to peek.` and return `-1`.
   * Otherwise, return `q->customers[q->front]` **without** removing the customer.
3. **Driver Test in `main()`:**
   * Enqueue `101`, `102`, `103` and print the queue.
   * Call `peek(&line)` and `dequeue(&line)`, then print the queue again.
   * Dequeue the remaining two customers, then call `dequeue(&line)` once more to demonstrate **Queue Underflow**, and print the queue.
   * Verify your program produces the exact output below and paste your code + terminal screenshot.

#### 🖥️ Expected Output (Task 2):
```text
=== Task 2: Array Queue Operations ===

Enqueued: 101
Enqueued: 102
Enqueued: 103
Payment Line (FRONT -> REAR): [101] [102] [103] 

Next customer to pay (peek): 101
Served customer (dequeue): 101
Payment Line (FRONT -> REAR): [102] [103] 

Served customer (dequeue): 102
Served customer (dequeue): 103
[Error] Queue Underflow! Payment line is empty.
Payment line is EMPTY.
```

---

### Task 3: Real-World Application – Payment Line Simulation

Extend your array-based queue from Task 2 by adding one helper function and simulating a checkout counter:

```c
// Helper function prototype to implement:
int getWaitingCount(const Queue *q);
```

#### Requirements:
1. **`getWaitingCount(const Queue *q)`:**
   * Return `0` if the queue is empty.
   * Otherwise, return `q->rear - q->front + 1`.
2. **Checkout Simulation in `main()`:**
   * **Step 1:** Customers `101`, `102`, and `103` join the payment line (`enqueue`). Print the queue, the number of waiting customers (`getWaitingCount`), and who is next (`peek`).
   * **Step 2:** The first two customers complete payment and leave (`dequeue` twice).
   * **Step 3:** Customer `104` joins the line (`enqueue`). Print the updated queue and waiting count.
   * **Step 4:** Serve all remaining customers using a `while (!isEmpty(&line))` loop, then call `dequeue(&line)` once more to trigger **Queue Underflow**, and print the final waiting count (`0`).
   * Verify your terminal matches the expected output below and include your code + screenshot.

#### 🖥️ Expected Output (Task 3):
```text
=== Task 3: Payment Line Simulation ===

Customer 101 joined the payment line.
Customer 102 joined the payment line.
Customer 103 joined the payment line.
Payment Line (FRONT -> REAR): [101] [102] [103] 
Customers waiting: 3
Next in line: 101

Customer 101 completed payment.
Customer 102 completed payment.
Customer 104 joined the payment line.
Payment Line (FRONT -> REAR): [103] [104] 
Customers waiting: 2

Customer 103 completed payment.
Customer 104 completed payment.
[Error] Queue Underflow! No customers waiting.
Customers waiting: 0
```

---

## 📄 DYS Submission Template

Copy and paste the template below into your Microsoft Word document (`.docx`), write your answers and paste your code/screenshots, and upload it to **DYS (Ders Yönetim Sistemi)**:

```text
================================================================================
                        MUĞLA SITKI KOÇMAN UNIVERSITY
                             FACULTY OF ENGINEERING
                        DEPARTMENT OF SOFTWARE ENGINEERING
                        SE2009 - LAB 08 EVALUATION REPORT
================================================================================

STUDENT INFORMATION:
• Full Name: [Your Name and Surname]
• Student ID: [Your Student ID]
• GitHub Username: se-[Your Student ID]
• Submission Date: [DD/MM/YYYY]
• OneDrive View/Download Link: [Paste Your Accessible OneDrive Sharing Link Here]

--------------------------------------------------------------------------------
TASK 1: CONCEPTUAL & FIFO TRACING QUESTIONS
Your Answer:
(Explain FIFO vs. LIFO with the payment line example, front/rear = -1,
Overflow/Underflow, and trace the 5 queue operations.)


TASK 2: ARRAY-BASED QUEUE OPERATIONS (DEQUEUE & PEEK)
Your Answer & Source Code:
(Paste your complete C code implementing dequeue and peek.
Include terminal screenshot matching the Expected Output.)


TASK 3: PAYMENT LINE SIMULATION (GETWAITINGCOUNT & CHECKOUT FLOW)
Your Answer & Source Code:
(Paste your complete C code implementing getWaitingCount and the checkout
simulation. Include terminal screenshot matching the Expected Output.)

================================================================================
```
