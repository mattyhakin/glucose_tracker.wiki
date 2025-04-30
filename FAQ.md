# Frequently Asked Questions (FAQ)

<details>
<summary><strong>1. Do I need to install anything to use this app?</strong></summary>

Nope! The app runs entirely in your browser via Streamlit Cloud. Just visit the [live app](https://glucosetracker-4nhbmymvcbnhqdgpx79vjn.streamlit.app/) and you’re good to go.

</details>

<details>
<summary><strong>2. How do I start with a clean set of data?</strong></summary>

Use the reset script provided:
python reset_data.py
</details>

<details>
<summary><strong>3. Where is my data stored?</strong></summary>

All of your glucose, HbA1c, and supply records are stored as .csv files inside the /data/ folder.
</details>

<details>

<summary><strong>4. Can I import my own glucose data?</strong></summary>

Yes! Use the Import CSV option in the app. To help you get started, a correctly formatted file is available in /examples/import_me.csv.
</details>

<details>

<summary><strong>5. What if I accidentally delete my data?</strong></summary>

Just run:
python reset_data.py

That will restore the blank template files from the /templates/ folder.
</details>

<details>
<summary><strong>6. Can I use this app on my phone or tablet?</strong></summary>

Yes! The app is responsive and mobile-friendly. We recommend landscape mode on smaller screens.

</details>

<details>
<summary><strong>7. Can I track insulin doses or medication timings?</strong></summary>

Not yet — but this is on the roadmap for a future release. Stay tuned via [milestones](https://github.com/mattyhakin/glucose_tracker/milestones).

</details>

<details>
<summary><strong>8. Is my data private?</strong></summary>

Your data stays in the repo where the app is deployed. If you’re using GitHub and Streamlit Cloud, consider making your repo private for full control.

</details>

<details>
<summary><strong>9. How can I contribute to this project?</strong></summary>

We welcome contributions! See our [CONTRIBUTING.md](https://github.com/mattyhakin/glucose_tracker/wiki/FAQ/CONTRIBUTING.md) for details. In short:
	•	Fork the repo
	•	Create a new branch
	•	Make your changes
	•	Open a Pull Request

</details>