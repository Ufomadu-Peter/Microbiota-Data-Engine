import pandas as pd

# Mock raw data (This is what you would "Extract" from an API)
raw_papers = [
    {"title": "Microbiota and Brain Health", "year": "2023", "impact": 8.5},
    {"title": "None", "year": "2022", "impact": 5.0},  # Messy data
    {"title": "Metabolic Pathways in Gut", "year": "2024", "impact": 9.2},
    {"title": "Protein Metabolism Study", "year": "2023", "impact": None} # Missing value
]

def clean_data(data):
    df = pd.DataFrame(data)
    
    # 1. Remove rows with missing titles
    df = df[df['title'] != "None"]
    
    # 2. Fill missing impact scores with the average
    avg_impact = df['impact'].mean()
    df['impact'] = df['impact'].fillna(avg_impact)
    
    # 3. Sort by year (Most recent first)
    df = df.sort_values(by='year', ascending=False)
    
    return df

cleaned_df = clean_data(raw_papers)
print("Cleaned Data for Loading:")
print(cleaned_df)
