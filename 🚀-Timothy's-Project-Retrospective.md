

# 🚀 Project Retrospective

We started this project a few weeks ago with a simple toy scope, but as things progressed we expanded far beyond the original plan. While this exploration was **fun**, **educational**, and showed strong collaboration, it also pulled us away from producing a fully polished microservice. For future employer-facing projects, keeping the scope tighter and focusing on a clean, finished deliverable may serve us better — but the teamwork and enjoyment were definitely highlights. 😄

---

## 🔧 Cross-Platform Expansion Challenges

One major source of scope creep came from getting the project running on **both macOS and Windows**, which introduced unexpected hurdles:

* 🍎 macOS had **two Python versions** installed (system Python 3.9 and a Homebrew-installed one). The project required Python **3.10**, which caused delays.
* ⚙️ The **scikit-learn** model was tied to a specific version, and the Mac environment wasn’t up to date, causing errors until upgraded.

These issues took time to debug and made it clear that future projects should include:

* ✔️ A **version checker** in the code (to warn users automatically)
* ✔️ Clearer documentation of required versions

---

## 📄 Documentation & Requirements Matter

Good documentation turned out to be more important than we expected — especially since we were working **asynchronously**.

Some key lessons:

* 📝 Missing or outdated instructions in the README caused duplicated work.
* 📦 We should list **all dependencies with explicit versions** in `requirements.txt` to avoid environment mismatches (e.g., scikit-learn).
* ⚠️ Rapid “vibe programming” made it easy to skip documentation, but since the LLM writes much of the code, documentation becomes even more crucial.

---

## 👫 Collaboration Takeaways

Despite the hiccups, the project showed:

* 🤝 Strong teamwork between two people
* ⚡ Fast iteration and creativity
* 😄 Lots of fun exploring features and ideas

But it also highlighted the need for:

* 📚 Better async communication
* 🧭 Clearer decision-making and tracking
* 🛠️ Documenting changes before moving too fast

---

## 🔮 Future Work & Notes

* The **"Future Work"** section (similar to Wikipedia-style project pages) is something we want to keep using.
* A previous AI-generated retrospective wasn’t useful — structured prompts help.
* 🧪 **Testing** should be a much larger part of the workflow for a professional example project. We drifted toward feature-adding rather than microservice polish.

---

## ✅ Overall Takeaway

Nothing here is “bad” — we had fun, learned a ton, and built something interesting. But for future polished projects, we should:

* 🎯 Keep the scope focused
* 📘 Document early and often
* 🧪 Prioritize testing
* 🖥️ Ensure environment consistency
* 🧵 Communicate clearly when working asynchronously

Great project, great lessons, great teamwork. 🚀

---

If you'd like, I can also format this into a `RETROSPECTIVE.md` file with a header, footer, or table of contents.
