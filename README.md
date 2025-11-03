DATA FLOW:
Data Flow is the process and path that data follows from where it is created to where it is used or stored.

PROCESS:
Source → Ingestion → Processing → Storage → Visualization

REAL TIME EXAMPLE:
Source = live score update (Dhoni hits 6)
Processing = record the player and runs
Storage = keep in a small table
Display = show who scored how many runs


IMPLEMENTATION:
# ---- Source ----
live_data = [
    ("Dhoni", 6),
    ("Kohli", 4),
    ("Rohit", 1),
    ("Dhoni", 2)
]
# ---- Processing ----
scores = {}  # acts as storage
for player, runs in live_data:
    if player in scores:
        scores[player] += runs
    else:
        scores[player] = runs
# ---- Display ----
print("🏏 Player Scores:")
for p, r in scores.items():
    print(f"{p}: {r} runs")
#------------if need more....................




DATA LAKE:
A Data Lake is a large storage system that holds all types of raw data — structured, semi-structured, and unstructured.

PROCESS:
Raw Data Collection → Storage → Usage

REAL TIME EXAMPLE:
Raw match scores (CSV)
Player images (JPG)
Commentary audio (MP3)

IMPLEMENTATION:
# ---- Raw Data (Different Formats) ----
raw_csv = [
    {"Player": "Dhoni", "Runs": "45"},
    {"Player": "Kohli", "Runs": "78*"},
    {"Player": "Rohit", "Runs": "DNP"}
]

raw_json = {"Match": 1, "Venue": "Chennai", "Date": "2025-04-05"}
raw_image = "player_photo_dhoni.jpg"  # just a file name for now

# ---- Store everything in one place (Data Lake) ----
data_lake = {
    "Raw_CSV": raw_csv,
    "Raw_JSON": raw_json,
    "Raw_Image": raw_image
}

# ---- Display ----
print("🪣 Data Lake Contents (Unprocessed Raw Data):")
for key, value in data_lake.items():
    print(f"{key}: {value}")





DATA WAREHOUSE:
A Data Warehouse is a central storage system where cleaned, structured, and processed data

PROCESS:
Collect from Data Lake → Clean & Transform → Store in Tables → Usage

REAL TIME IMPLEMENTATION
Score Summary
Who finished the match?/ who won the match?

IMPLEMENTAION:
# ---- Data from Data Lake (raw) ----
data_lake = [
    {"Player": "Dhoni", "Runs": "45"},
    {"Player": "Kohli", "Runs": "78*"},
    {"Player": "Rohit", "Runs": "DNP"}
]

# ---- Clean & Transform (ETL process) ----
cleaned_data = []

for item in data_lake:
    if item["Runs"] != "DNP":  # ignore players who didn’t play
        runs = int(item["Runs"].replace("*", ""))  # remove not out symbol
        cleaned_data.append({"Player": item["Player"], "Runs": runs})

# ---- Store in Data Warehouse (structured) ----
data_warehouse = {
    "Player_Stats": cleaned_data
}

# ---- Display ----
print("🏢 Data Warehouse (Processed & Structured Data):")
for record in data_warehouse["Player_Stats"]:
    print(f"{record['Player']}: {record['Runs']} runs")

https://youtu.be/yRerKDM1h74?si=tIo3MpIP7qpr6lCP


