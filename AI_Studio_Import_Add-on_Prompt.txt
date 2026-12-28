
import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# Page Configuration
st.set_page_config(page_title="Institute Student Dashboard",
                   layout="wide")

# Title
st.title("🎓 Institute – Student Performance Dashboard")
st.subheader("Student-wise Marks Analysis")

# Sample Student Data
data = {
    "Student Name": [
        "Aarav", "Priya", "Rahul", "Sneha",
        "Rohan", "Ananya", "Karan", "Meera"
    ],
    "Marks": [85, 92, 76, 88, 65, 95, 72, 81]
}

df = pd.DataFrame(data)

# Display Data
st.write("### Student Marks Data")
st.dataframe(df, use_container_width=True)

# Create Bar Chart
st.write("### Student-wise Marks")

fig, ax = plt.subplots(figsize=(10, 5))

ax.bar(df["Student Name"], df["Marks"])

ax.set_xlabel("Student Names")
ax.set_ylabel("Marks")
ax.set_title("Student Performance Analysis")
ax.set_ylim(0, 100)

# Display marks above bars
for i, marks in enumerate(df["Marks"]):
    ax.text(i, marks + 1, str(marks),
            ha="center", fontsize=10)

plt.xticks(rotation=30)
plt.tight_layout()

# Display Chart
st.pyplot(fig)

# Performance Summary
st.write("### Performance Summary")

col1, col2, col3 = st.columns(3)

col1.metric("Total Students", len(df))
col2.metric("Average Marks", round(df["Marks"].mean(), 2))
col3.metric("Highest Marks", df["Marks"].max())
