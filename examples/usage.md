## 📦 Installation

### Global install
```sh
npm install -g @jashg91/gitpusher
```

Now you can run `gitpusher` anywhere.

---

## 🚀 Usage

First time setup in your project like always you do:
```sh
git init
git remote add origin <your-repo-url>
```

Then push your code:

```sh
# With your own message
gitpusher "bhai push it"

# Another fun example
gitpusher "project khatam 🚀"
```
## 🛠 Example Output

```
✔ 📂 Files staged
✔ 🤖 Commit message: "fix: added login flow"
✔ 🚀 Code pushed to origin/main
```

## 📌 Note
- Make sure you have **Git installed** and configured on your system.
- Ensure you are inside a **Git-initialized project** before running commands.
- If you’re using AI commit messages, don’t forget to **set your API key** (see README).
- For any issues or suggestions, feel free to contribute (see [Contribute Section](./README.md#-contribute)).