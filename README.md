# 🇧🇯 BhojpuriLang: Client-Side Interpreter

> **Bhojpuri me Code, Browser me Output. गजब बा! (Code in Bhojpuri, Output in the Browser. Awesome!)** 

BhojpuriLang is an experimental, client-side (pure JavaScript) interpreter designed to execute code written using Bhojpuri language keywords. It provides a simple, interactive terminal environment for educational and fun exploration of custom language design and the Bhojpuri language.

---

## ✨ Features

* **Bhojpuri Syntax:** Execute control flow structures (`agar`/`warna`) and loops (`jabtak`) using Bhojpuri keywords.
* **Zero Dependencies:** Runs entirely in the browser using HTML, Tailwind CSS (for styling), and custom JavaScript logic.
* **Queue-Based Interpreter:** Handles variable assignment, arithmetic operations, and sequential execution flow.

---

## 🚀 How to Use It

This is a single-file project. You don't need to install anything!

1. **Clone the Repository:**
    ```bash
    git clone https://github.com/tiwari2705/BhojpuriLang.git
    cd BhojpuriLang
    ```
2. **Open the File:** Open `index.html` directly in any modern web browser (Chrome, Firefox, Edge).
3. **Start Coding!** Write your BhojpuriLang code in the "Code Likhe Ke Jagah" textarea and press **Chalaiye (Run Code)**.

---

## 📖 BhojpuriLang Syntax & Keywords

The language uses JavaScript syntax for expressions and operations but replaces core keywords with Bhojpuri terms.

| Functionality | Bhojpuri Keyword 
| **Start/End**  | `suru kar ... bas kar` 
| **Output**     | `bol`  
| **Input**      | `puchho`  
| **If**         | `agar`  
| **Else**       | `warna` 
| **For Loop**   | `jabtak` | `jabtak (i=1; i<=5; i=i+1) { ... }` 
| **Assignment** | `=` 
| **Assignment** | `a = 10` 

---

### **Example Program (Jabtak Loop)**

This code asks for a score, checks if the user passed, and then runs a loop.

```bhojpuri
suru kar
    puchho score

    agar (score > 50)
    {
        bol "Paas ho gail! (Passed!)"
    }
    warna
    {
        bol "Fail ho gail! (Failed!)"
    }
    
    # Loop to print numbers 1 to 4
    bol "Loop suru ba..."
    jabtak (i = 1; i <= 4; i = i + 1)
    {
        bol "Cycle number: " + i
    }

bas kar

