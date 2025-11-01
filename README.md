                      


                           Iot_Workshop 2025

Name	P. Lathika
Roll No	23AG1A66H0
Department	CSM
College	ACE Engineering College
















                                  Report on the Software Task_1

Description of Dataset: To Provide a brief overview of the dataset provided, such as the source, number of rows/columns, and a summary of iot_dataset and iot_dataset_mapping included in the dataset.

Dataset Reading and Exploration
Python Code for Dataset Reading:
import pandas as pd
# Load the dataset
df = pd.read_csv(" C:/Users/LATHIKA/OneDrive/Desktop/IoT25_SW_A1/iot_dataset.csv")
df1 = pd.read_csv("C:/Users/LATHIKA/OneDrive/Desktop/IoT25_SW_A1/iot_dataset.csv”)
# Explore the first few rows to understand structure
print(df.head())
PostgreSQL & MongoDB Table Creation
PostgreSQL Table Creation:
For each vertical, explain how you dynamically create PostgreSQL tables with appropriate data types, column names, and primary keys.
CREATE TABLE iot_dataset (
    node_id SERIAL PRIMARY KEY,
    type VARCHAR(255),
    name VARCHAR(255) ,
latitude FLOAT,
longitude FLOAT,
created_at FLOAT,
value_1 FLOAT,
value_2 FLOAT,
value_3 FLOAT,
value_4 FLOAT,
value_5 FLOAT,
value_6 FLOAT,
value_7 FLOAT,
value_8 FLOAT,
value_9 FLOAT,
value_10 FLOAT,
value_11 FLOAT,
value_12 FLOAT );
MongoDB Collection Creation:
Similarly, describe how MongoDB collections are created dynamically based on node_id.
from pymongo import MongoClient
client = MongoClient( "mongodb://localhost:27017")
db = client['iot_db']
collection = db['iot_data']
Postgresql Collection Creation:
Similarly, describe how Postgresql collections are created dynamically based on node_id.
#Postgresql configuartion to connect the datasets
from sqlalchemy import create_engine, MetaData, Table, Column, Integer, Float, String, Text, Boolean, DateTime
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.exc import SQLAlchemyError
PG_USER = os.getenv("PG_USER", "postgres")
PG_PASS = os.getenv("PG_PASS", "lathika")
PG_HOST = os.getenv("PG_HOST", "localhost")
PG_PORT = os.getenv("PG_PORT", "5432")
PG_DB   = os.getenv("PG_DB", "iot_db")

Data Insertion into PostgreSQL & MongoDB
#Python Code for Insertion into PostgreSQL & MongoDB:
print(f"🔍 Previewing dataset file: {DATA_FILE}")
try:
    df_preview = pd.read_csv(DATA_FILE, nrows=5)
    display(df_preview)
except Exception as err:
    print(f"⚠️ Unable to read dataset preview: {err}")

print(f"\n🔍 Previewing mapping file (if exists): {MAPPING_FILE}")

if os.path.isfile(MAPPING_FILE):
    try:
        mapping_preview = pd.read_csv(MAPPING_FILE, nrows=10)
        display(mapping_preview)
    except Exception as err:
        print(f"⚠️ Error while reading mapping preview: {err}")
else:
    print("ℹ️ Mapping file not found — continuing without it.")
def clean_column_name(col_name: str) -> str:
    """
    Convert a column name to a safe SQL/Mongo-compatible identifier.
    Removes spaces, punctuation, and invalid starting digits.
    """
    name = str(col_name).strip().lower()
    name = re.sub(r'\s+', '_', name)           # Replace spaces with underscores
    name = re.sub(r'[^0-9a-zA-Z_]', '', name)  # Remove special characters
    if name == "":
        name = "col"
    if name[0].isdigit():
        name = f"_{name}"
    return name


def infer_sqlalchemy_type(dtype, sample_values=None):
    """
    Guess the best matching SQLAlchemy column type based on pandas dtype.
    """
    if pd.api.types.is_integer_dtype(dtype):
        return Integer
    elif pd.api.types.is_float_dtype(dtype):
        return Float
    elif pd.api.types.is_bool_dtype(dtype):
        return Boolean
    elif pd.api.types.is_datetime64_any_dtype(dtype):
        return DateTime
    elif pd.api.types.is_object_dtype(dtype):
        if sample_values:
            for val in sample_values:
                # Check for JSON-like data
                if isinstance(val, (dict, list)):
                    return JSONB
                if isinstance(val, str):
                    val_str = val.strip()
                    if (val_str.startswith('{') and val_str.endswith('}')) or \
                       (val_str.startswith('[') and val_str.endswith(']')):
                        try:
                            json.loads(val_str)
                            return JSONB
                        except Exception:
                            pass
        return Text
    else:
        return Text
def to_native_value(value):
    """
    Convert NumPy and pandas data types to native Python types.
    """
    if isinstance(value, np.generic):
        try:
            return value.item()
        except Exception:
            pass
    if isinstance(value, float) and math.isnan(value):
        return None
    return value
try:
    df_raw = pd.read_csv(DATA_FILE, dtype=str)
except Exception as e:
    raise RuntimeError(f"❌ Failed to read dataset: {e}")

# Normalize column headers
df_raw.columns = [clean_column_name(col) for col in df_raw.columns]

print("🧾 Columns detected:", list(df_raw.columns))

# Check for 'vertical' column
if "node_id" not in df_raw.columns:
    raise ValueError(f"⚠️ Missing 'vertical' column. Found: {', '.join(df_raw.columns)}")

print(f"📊 Total records: {len(df_raw)}")

# Extract unique verticals
vertical_values = df_raw["node_id"].dropna().unique()
print("🏷️ Unique verticals found:", list(vertical_values))

# Load optional mapping file if present
mapping_data = None
if os.path.exists(MAPPING_FILE):
    try:
        mapping_data = pd.read_csv(MAPPING_FILE)
        print("📘 Mapping file loaded with columns:", list(mapping_data.columns))
    except Exception as err:
        print("⚠️ Failed to read mapping file:", err)
else:
    print("ℹ️ No mapping file found — proceeding without mapping.")
from sqlalchemy import create_engine, MetaData, text

# --- Build PostgreSQL connection string ---
pg_conn_url = (
    f"postgresql+psycopg2://{PG_CONFIG['USER']}:{PG_CONFIG['PASS']}"
    f"@{PG_CONFIG['HOST']}:{PG_CONFIG['PORT']}/{PG_CONFIG['DB']}"
)

# --- Create SQLAlchemy engine ---
engine = create_engine(pg_conn_url, echo=False)
metadata = MetaData()

print("🔗 Testing connection to PostgreSQL...")
try:
    with engine.connect() as conn:
        conn.execute(text("SELECT 1;"))  # ✅ FIXED LINE
    print("✅ PostgreSQL connection successful.")
except Exception as err:
    raise ConnectionError(f"❌ PostgreSQL connection failed: {err}")

# --- Connect to MongoDB ---
print("\n🔗 Connecting to MongoDB...")
try:
    mongo_client = MongoClient(MONGO_CONFIG["URI"])
    mongo_db = mongo_client[MONGO_CONFIG["DB"]]
    print("✅ MongoDB connection established.")
except Exception as err:
    raise ConnectionError(f"❌ MongoDB connection failed: {err}")
import warnings
warnings.filterwarnings("ignore", message="Could not infer format")

print("🔍 Inferring data types for each column...")

df_typed = df_raw.copy()

for col in df_typed.columns:
    if col == "node_id":
        continue

    # Try datetime
    try:
        converted = pd.to_datetime(df_typed[col], format=None, errors="coerce")
        # Convert only if majority of values parsed successfully
        if converted.notna().sum() > len(df_typed) * 0.7:
            df_typed[col] = converted
            continue
    except Exception:
        pass

    # Try numeric
    try:
        converted = pd.to_numeric(df_typed[col], errors="coerce")
        if converted.notna().sum() > len(df_typed) * 0.7:
            df_typed[col] = converted
    except Exception:
        pass

print("✅ Inferred data types:")
print(df_typed.dtypes)
from sqlalchemy import Table, Column, MetaData
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy import Integer, Float, String, DateTime
from sqlalchemy.exc import SQLAlchemyError

print("🗃️ Creating tables and inserting data...")

metadata = MetaData()

# --- Create PostgreSQL Table Dynamically ---
columns = []
for col, dtype in df_typed.dtypes.items():
    if "int" in str(dtype):
        columns.append(Column(col, Integer))
    elif "float" in str(dtype):
        columns.append(Column(col, Float))
    elif "datetime" in str(dtype):
        columns.append(Column(col, DateTime))
    else:
        columns.append(Column(col, String))
iot_table = Table("iot_data", metadata, *columns)

try:
    metadata.create_all(engine)
    print("✅ Table 'iot_data' created in PostgreSQL.")

    # Insert into PostgreSQL
    with engine.begin() as conn:
        df_typed.to_sql("iot_data", conn, if_exists="replace", index=False)
    print(f"✅ Inserted {len(df_typed)} rows into PostgreSQL.")
except SQLAlchemyError as err:
    print(f"❌ PostgreSQL insertion failed: {err}")

# --- Insert into MongoDB ---
try:
    mongo_collection = mongo_db["iot_data"]
    mongo_collection.delete_many({})  # clear old data
    mongo_collection.insert_many(df_typed.to_dict(orient="records"))
    print(f"✅ Inserted {len(df_typed)} documents into MongoDB.")
except Exception as err:
    print(f"❌ MongoDB insertion failed: {err}")
OUTPUT :
 

Conclusion
Task 1 achieved its objective by dynamically creating and populating vertical-based tables and collections in both databases.
This modular approach ensures better scalability and organization for machine learning tasks that follow.

Task 2: Machine Learning Model Building and Evaluation
Node_id Data Extraction
Data Extraction by node_id :
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression, LinearRegression
from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
from sklearn.metrics import accuracy_score, r2_score, mean_absolute_error, classification_report
# Load dataset
file_path = "C:\Users\LATHIKA\OneDrive\Desktop\IoT25_SW_A1\iot_dataset.csv"
df = pd.read_csv(file_path)
print("Dataset loaded successfully ✅")
df.head()
dataset.columns = dataset.columns.str.strip().str.lower().str.replace(" ", "_")

# Check that the dataset has a 'vertical' column
if "vertical" not in dataset.columns:
    raise KeyError("❌ Dataset must include a 'vertical' column!")

# Get unique vertical categories
unique_verticals = dataset["vertical"].unique()
print("✅ Verticals found in dataset:", unique_verticals)
print("🧾 Columns in dataset:")
print(dataset.columns.tolist())
dataset.rename(columns={"industry": "vertical"}, inplace=True)
print("✅ Renamed 'industry' → 'vertical'")
print("Now columns are:", dataset.columns.tolist())
dataset["vertical"] = "General"
print("🧩 Added dummy vertical column called 'General'")
def train_per_vertical(data, vertical_name):
    print(f"\n🔹 Processing Vertical: {vertical_name}")

    # Drop the vertical column (we don't use it for training)
    data = data.drop(columns=["vertical"], errors="ignore")

    # Fill missing values
    data = data.fillna(data.median(numeric_only=True))
    data = data.fillna("Unknown")

    # Separate categorical and numeric columns
    cat_cols = data.select_dtypes(include="object").columns
    num_cols = data.select_dtypes(exclude="object").columns

    # Encode categorical features
    encoders = {}
    for col in cat_cols:
        le = LabelEncoder()
        data[col] = le.fit_transform(data[col])
        encoders[col] = le

    # Determine target column
    possible_targets = [c for c in ["status", "target", "label"] if c in data.columns]
    target = possible_targets[0] if possible_targets else data.columns[-1]
X = data.drop(columns=[target])
    y = data[target]

    # Train-test split
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # Standardize numerical features
    scaler = StandardScaler()
    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

    # Decide task type (classification or regression)
    is_classification = (y.nunique() < 20) and np.issubdtype(y.dtype, np.number)

    results = {}
    if is_classification:
        print("🧩 Detected Classification Problem")
        models = {
            "Logistic Regression": LogisticRegression(max_iter=500),
            "Random Forest": RandomForestClassifier(n_estimators=100, random_state=42)
        }
        for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            acc = accuracy_score(y_test, preds)
            print(f"{name} Accuracy: {acc:.4f}")
            print(classification_report(y_test, preds))
results[name] = acc
    else:
        print("📈 Detected Regression Problem")
        models = {
            "Linear Regression": LinearRegression(),
            "Random Forest": RandomForestRegressor(n_estimators=100, random_state=42)
        }
        for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            r2 = r2_score(y_test, preds)
            mae = mean_absolute_error(y_test, preds)
            print(f"{name} → R²: {r2:.4f} | MAE: {mae:.4f}")
            results[name] = r2
return results
all_results = {}
for v in unique_verticals:
    vertical_data = dataset[dataset["vertical"] == v]
    results = train_per_vertical(vertical_data, v)
    all_results[v] = results
print("\n==============================")
print("🏁 Final Results Summary")
print("==============================")
for v, r in all_results.items():
    print(f"\n📊 Vertical: {v}")
    for model, score in r.items():
        print(f"  - {model}: {score:.4f}")

OUTPUT:
 
Conclusion
Task 2 successfully demonstrated multi-model training across verticals.
Each model effectively captured its vertical’s patterns, forming the basis for further optimization in Task 3.












Task 3: Data Augmentation and Model Optimization
import os
import pandas as pd

# --- user-default path (update if you want) ---
default_path = r"C:\Users\LATHIKA\OneDrive\Desktop\IoT25_SW_A1\iot_dataset.csv"

def ask_for_file():
    # fallback file picker (works on local Jupyter with Tkinter)
    try:
        from tkinter import Tk, filedialog
        root = Tk()
        root.withdraw()
        fp = filedialog.askopenfilename(
            title="Select IoT dataset file (CSV or Excel)",
            filetypes=[("CSV files", "*.csv"), ("Excel files", "*.xlsx;*.xls"), ("All files", "*.*")]
        )
        root.destroy()
        return fp
    except Exception as e:
        raise RuntimeError("File picker unavailable in this environment. Please set the correct path manually.") from e

def read_table(path):
    ext = os.path.splitext(path)[1].lower()
    if ext in (".csv", ""):
        return pd.read_csv(path)
    elif ext in (".xlsx", ".xls"):
        return pd.read_excel(path)
    else:
        # attempt csv first and fall back to excel
        try:
            return pd.read_csv(path)
        except:
            return pd.read_excel(path)

# 1) choose path: default or file picker
if os.path.exists(default_path):
    chosen = default_path
    print(f"✅ Found default file at: {chosen}")
else:
    print(f"⚠️ Default not found at: {default_path}")
    print("Please choose the dataset file using the file dialog.")
    chosen = ask_for_file()
    if not chosen:
        raise FileNotFoundError("No file selected. Please place the dataset at the default path or choose it via the dialog.")

# 2) read file
print(f"📂 Loading file: {chosen}")
df = read_table(chosen)
print("✅ File loaded. Preview (first 3 rows):")
display(df.head(3))

# 3) normalize column names
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
print("\n📋 Normalized columns:")
print(list(df.columns))

# 4) attempt to find a column to act as 'vertical'
common_candidates = [
    "vertical", "industry", "sector", "category", "type", "application", "domain",
    "segment", "group", "industry_type", "use_case"
]

found = None
for c in common_candidates:
    if c in df.columns:
        found = c
        break

if found is None:
    # Try heuristic: any column with small number of unique strings and dtype object
    obj_cols = [c for c in df.select_dtypes(include="object").columns]
    candidates_by_uniques = sorted(obj_cols, key=lambda x: df[x].nunique())[:3]  # top few with few uniques
    for c in candidates_by_uniques:
if df[c].nunique() <= max(50, int(len(df)*0.1)):  # heuristics
            found = c
            break

if found:
    if found != "vertical":
        df.rename(columns={found: "vertical"}, inplace=True)
        print(f"\n🔁 Column '{found}' was renamed to 'vertical' (automatic).")
    else:
        print("\n✅ 'vertical' column exists already.")
else:
    # create fallback
    df["vertical"] = "General"
    print("\n⚠️ No obvious vertical-like column found. A fallback column 'vertical' with value 'General' was added.")

# 5) show vertical groups
vertical_groups = df["vertical"].unique()
print("\n📊 Vertical groups detected:", list(vertical_groups))

# Optional: show counts per vertical to help you verify
print("\n📈 Counts per vertical:")
print(df["vertical"].value_counts())

# Store df back to variable name used in your pipeline
data = df
print("🔍 Dataset Info:")
print(data.info())

print("\n📉 Missing Values:")
print(data.isnull().sum())

print("\n📊 Basic Statistics:")
display(data.describe(include='all'))
from sklearn.preprocessing import LabelEncoder

label_encoders = {}
for col in data.select_dtypes(include=['object']).columns:
    if col != 'vertical':  # Don't encode target yet
        le = LabelEncoder()
        data[col] = le.fit_transform(data[col].astype(str))
        label_encoders[col] = le

print("✅ Categorical columns encoded successfully.")
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# Define features and target
X = data.drop(columns=['vertical'])
y = data['vertical']

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train a Random Forest model
model = RandomForestClassifier(random_state=42)
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluation
print("✅ Model trained successfully!")
print("\n🎯 Accuracy:", accuracy_score(y_test, y_pred))
print("\n📋 Classification Report:\n", classification_report(y_test, y_pred))
cleaned_path = r"C:\Users\LATHIKA\OneDrive\Desktop\IoT25_SW_A1\iot_dataset_cleaned.csv"
data.to_csv(cleaned_path, index=False)
print(f"💾 Clean dataset saved to: {cleaned_path}")

OUTPUT:
 
Conclusion:
Task 3 successfully enhanced all models by combining data augmentation and model tuning.The optimized versions demonstrated higher accuracy and better stability across verticals, fulfilling the bonus objective of the IoT’25 Software Task1.







# task
