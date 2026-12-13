import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

sns.set_theme(style="whitegrid")

# Load dataset (uses local file if already saved from Task 1, otherwise fetches from seaborn)
try:
    df = pd.read_csv("penguins_raw.csv")
except FileNotFoundError:
    df = sns.load_dataset("penguins")

print("Rows, Columns:", df.shape)
print("\nMissing values:\n", df.isna().sum())

# 1. Summary statistics
print("\nNumeric summary:\n", df.describe().round(2))
print("\nCategorical summary:\n", df.describe(include="object"))

num_cols = ["bill_length_mm", "bill_depth_mm", "flipper_length_mm", "body_mass_g"]

# 2. Histograms for numeric features
fig, axes = plt.subplots(2, 2, figsize=(10, 7))
for ax, col in zip(axes.flat, num_cols):
    sns.histplot(df[col].dropna(), kde=True, ax=ax, bins=20)
    ax.set_title(f"{col} distribution")
plt.tight_layout()
plt.savefig("histograms.png", dpi=150)
plt.close()

# 3. Boxplots across species to check spread and outliers
fig, axes = plt.subplots(2, 2, figsize=(11, 8))
for ax, col in zip(axes.flat, num_cols):
    sns.boxplot(data=df, x="species", y=col, ax=ax)
    ax.set_title(f"{col} by species")
plt.tight_layout()
plt.savefig("boxplots_by_species.png", dpi=150)
plt.close()

# 4. Pairplot colored by species
pairplot = sns.pairplot(df, vars=num_cols, hue="species", corner=True)
pairplot.savefig("pairplot_species.png", dpi=150)
plt.close()

# 5. Correlation matrix on numeric features
corr = df[num_cols].corr().round(2)
print("\nCorrelation matrix:\n", corr)

plt.figure(figsize=(7, 5))
sns.heatmap(corr, annot=True, cmap="coolwarm", vmin=-1, vmax=1)
plt.title("Feature Correlation Heatmap")
plt.tight_layout()
plt.savefig("correlation_heatmap.png", dpi=150)
plt.close()

print("\nDone. Saved histograms.png, boxplots_by_species.png, pairplot_species.png, and correlation_heatmap.png")