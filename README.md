# 🧩 Customer Data Segregation Workflow (n8n)

This project is an **n8n workflow** designed to segregate customer data based on customizable criteria such as **country**, **name**, **email address**, and more. It uses a Google Sheet as the source of data and allows users to filter that data using logic conditions directly within n8n.

---

## 🚀 Features

- Manual trigger to execute workflow on demand
- Google Sheets integration for importing customer data
- Field editing for data preparation
- Conditional `IF/ELSE` logic for flexible filtering
- Outputs segregated data within the n8n environment

---

## 📂 Workflow Overview

1. **Trigger Node**: Workflow starts manually via the “Execute Workflow” button.
2. **Customer DataStore (n8n)**: References or stores customer data structure.
3. **Google Sheets Node**: Connects to a spreadsheet that holds raw customer data.
4. **Edit Field Node**: Allows field modifications for filtering or standardization.
5. **IF/ELSE Node**: Applies conditions to segregate customers based on selected criteria (e.g. country, email, name).
6. **Output**: Segregated data is displayed within n8n.

---

## 📋 Use Case Example

Imagine a scenario where a client wants to extract customer data only for people located in a specific country or with certain email domains. This workflow allows you to define such criteria and instantly receive filtered data without modifying the source sheet.

---

## ⚙️ Setup Instructions

### Prerequisites

- A running instance of **n8n**
- A **Google account** with Sheets API enabled
- A Google Sheet with the following type of structure:


### Setup Steps

1. Import or recreate this workflow in your n8n instance.
2. Authenticate your **Google Sheets** account inside n8n.
3. Configure the Google Sheets node to point to your specific sheet and worksheet.
4. Adjust the IF/ELSE logic to match your filtering requirements.
5. Click **Execute Workflow** to begin segregating customer data.

---

## 🧠 Logic Customization

You can customize the logic in the IF/ELSE node to match any of the following:

- Filter by **country** (e.g., "India", "USA", etc.)
- Filter by **email domain** (e.g., ends with `@company.com`)
- Filter by **name** or any other identifiable data

---

## 🛠 Optional Enhancements

- Export segregated data into a new Google Sheet
- Add a schedule trigger to automate segregation at intervals
- Connect to an email or webhook node to send the filtered results elsewhere

---

## 🖼️ Workflow Visualization (Optional)

> *(Insert screenshot or image of your workflow here for better clarity.)*

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 🙌 Credits

Created using [n8n](https://n8n.io) – an open-source workflow automation tool.
