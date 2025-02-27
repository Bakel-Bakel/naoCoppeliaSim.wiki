### **Documenting the Challenges and Justification for Writing Our Own Reinforcement Learning Code for NAO**
---

## **🔹 Introduction**
While attempting to use the `nao_rl` library for reinforcement learning on the NAO robot, we encountered numerous challenges. These challenges were primarily due to outdated dependencies, broken implementations, and poor maintainability. The issues required us to manually debug, rewrite, and adapt significant portions of the library. After extensive troubleshooting, we reached the conclusion that writing our own reinforcement learning code from scratch would be a more viable and scalable approach.

This document outlines the **challenges faced**, the **fixes applied**, and the **justification for developing our own solution**.

---

## **🔹 Key Challenges Faced with `nao_rl`**
### **1️⃣ Outdated Dependencies (Python 2.7)**
#### 🔴 **Issue:**  
- The `nao_rl` library was built for **Python 2.7**, which has been deprecated since **January 1, 2020**.  
- Many essential libraries (`gym`, `cv2`, `tensorflow`, etc.) no longer support Python 2.7, making it extremely difficult to install and use them.
  
#### ✅ **Fix:**  
- Installed an isolated **Python 2.7 virtual environment** using `pyenv`:
  ```bash
  pyenv install 2.7.18
  pyenv virtualenv 2.7.18 my_env
  pyenv activate my_env
  ```
- Installed legacy versions of dependencies:
  ```bash
  pip install gym==0.17.3 opencv-python==4.2.0.32
  ```
- **Problem:** This was still an unstable and fragile workaround.

#### ❌ **Why This Wasn't Sustainable:**  
- Security vulnerabilities in Python 2.7.
- Many packages dropped support, leading to installation failures.
- Future-proofing was impossible.

---
### **2️⃣ Broken Virtual Environment Setup**
#### 🔴 **Issue:**  
- `nao_rl` required `pyenv` and `pyenv-virtualenv`, but it was **not correctly loaded** into the shell.
- Running:
  ```bash
  pyenv activate my_env
  ```
  resulted in:
  ```
  pyenv: command not found
  ```

#### ✅ **Fix:**  
Added this to `~/.bashrc`:
```bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv virtualenv-init -)"
```
Then reloaded:
```bash
source ~/.bashrc
```
---
### **3️⃣ Syntax Errors Due to Python 3+ Syntax**
#### 🔴 **Issue:**  
- Many scripts used **Python 3 print syntax** (`print("text")`), but the code ran on Python 2.
- Example:
  ```python
  print("testing")  # Python 3 syntax (invalid in Python 2)
  ```
  **Error:**
  ```
  SyntaxError: invalid syntax
  ```

#### ✅ **Fix:**  
- Converted print statements to **Python 2 format**:
  ```python
  print "testing"  # Python 2 syntax
  ```

#### ❌ **Why This Wasn't Sustainable:**  
- Every script required **manual edits**.
- **Switching to Python 3 was impossible** due to dependencies.

---
### **4️⃣ `ImportError: No module named gym`**
#### 🔴 **Issue:**  
- `nao_rl` relied on `gym`, but it wasn't installed for Python 2.7.

#### ✅ **Fix:**  
```bash
pip install gym==0.17.3
```

#### ❌ **Why This Wasn't Sustainable:**  
- `gym 0.17.3` is old and lacks many new features.
- Incompatible with **modern reinforcement learning frameworks**.

---
### **5️⃣ `TypeError: 'bool' object is not iterable`**
#### 🔴 **Issue:**  
- `joints` was mistakenly set to `True` instead of a list.
- The script tried to iterate over `True`, causing:
  ```
  TypeError: 'bool' object is not iterable
  ```

#### ✅ **Fix:**  
- In **`VrepNAO.py`**, we **converted booleans into a valid list**:
  ```python
  if isinstance(joints, bool):
      print("WARNING: 'joints' was a boolean. Converting to default list.")
      joints = ["HeadYaw", "HeadPitch"]
  ```

#### ❌ **Why This Wasn't Sustainable:**  
- This **masked a deeper issue**: `joints=True` should **never** have happened in the first place.
- Poorly structured **data handling** within `nao_rl`.

---
### **6️⃣ `ImportError: No module named cv2`**
#### 🔴 **Issue:**  
- `nao_rl` required OpenCV (`cv2`), but Python 2 versions were no longer maintained.

#### ✅ **Fix:**  
Installed the last compatible OpenCV version:
```bash
pip install opencv-python==4.2.0.32
```

#### ❌ **Why This Wasn't Sustainable:**  
- OpenCV 4.2 is missing **newer AI-powered vision processing features**.
- Modern `cv2` versions only support **Python 3**.

---
### **7️⃣ Invalid Joint Selection (`select_active_joints()`)**
#### 🔴 **Issue:**  
- `select_active_joints()` expected a **list of joints**, but received **strings or booleans** instead.
- When `joints="Body"`, the function **iterated over `"B", "o", "d", "y"`**, causing joint name errors.

#### ✅ **Fix:**  
Modified **`select_active_joints()`** to:
```python
def select_active_joints(self, name_list):
    if isinstance(name_list, bool):  
        print("WARNING: 'joints' was a boolean. Fixing...")
        return ["HeadYaw", "HeadPitch"]

    if isinstance(name_list, str):
        name_list = [name_list]

    active_joints = []
    for name in name_list:
        try:
            active_joints += self.limbs[name]
        except KeyError:
            if name in self.joint_names:
                active_joints.append(name)
            else:
                print("WARNING: Invalid joint '{}'. Skipping...".format(name))

    return active_joints
```

#### ❌ **Why This Wasn't Sustainable:**  
- `nao_rl` had **bad data structures**, requiring constant fixes.

---
## **🔹 Final Justification for Writing Our Own RL Code**
After facing multiple issues, it became clear that **modifying `nao_rl` was not worth the effort**. Our key justifications for **writing our own reinforcement learning code** are:

1️⃣ **Python 2.7 is outdated and insecure.**  
   - Most dependencies no longer support it.  
   - Running `nao_rl` required fragile workarounds.

2️⃣ **Codebase was poorly structured and undocumented.**  
   - Hardcoded variables (`joints=True`).  
   - Debugging was difficult due to **lack of logging**.  

3️⃣ **Rewriting scripts was inefficient.**  
   - Fixing each issue required **modifying multiple files**.  
   - A **new, modular approach** would be **easier to maintain**.

4️⃣ **Modern RL frameworks are better.**  
   - TensorFlow/PyTorch + `gym`/`stable-baselines3` are designed for **Python 3**.
   - They offer **GPU acceleration, better APIs, and long-term support**.

---
## **🔹 The Plan for Our New RL Code**
**We will develop a modern reinforcement learning framework for the NAO robot that:**  
✅ **Uses Python 3.10+**  
✅ **Leverages modern RL frameworks (Stable-Baselines3, Gym, PyTorch, etc.)**  
✅ **Follows best software practices (modular, scalable, well-documented)**  
✅ **Removes dependencies on outdated libraries**  

---
## **🚀 Conclusion**
🔹 The **nao_rl library was too outdated and unreliable**.  
🔹 Fixing it **required constant rewrites**.  
🔹 **Writing our own RL code** is the only sustainable, future-proof solution.  

---
### **Now, Let’s Build the Future of NAO RL! 🚀**
Let me know if you'd like me to expand any section. 😊