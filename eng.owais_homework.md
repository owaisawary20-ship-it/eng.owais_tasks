```python
print("*****************************************************************************************************")
cat_a = [1, 2, 3, 4, 5]
cat_b = [10, 20, 30]

def calculate_stats(data):

    mean = sum(data) / len(data)

    maximum = max(data)

    return {
        "mean": mean,
        "max": maximum
    }

stats_a = calculate_stats(cat_a)
stats_b = calculate_stats(cat_b)

print(" نتائج الفئة ")
print(f"المتوسط: {stats_a['mean']}")
print(f"أعلى قيمة: {stats_a['max']}")

print("\n--- نتائج الفئة B ---")
print(f"المتوسط: {stats_b['mean']}")
print(f"أعلى قيمة: {stats_b['max']}")

print("************************************************ task 1 *********************************************")
from typing import List, Dict, Tuple

def calculate_statistics(data: List[float]) -> Dict[str, float]:
    if not data:
        return {"mean": 0.0, "max": 0.0, "min": 0.0}
    
    return {
        "mean": sum(data) / len(data),
        "max": max(data),
        "min": min(data)
    }

def normalize_data(data: List[float], method: str = "minmax") -> List[float]:
    if not data:
        return []
    
    if method == "minmax":
        min_val = min(data)
        max_val = max(data)

        if max_val == min_val:
            return [0.0] * len(data)
        return [(x - min_val) / (max_val - min_val) for x in data]
    return data

def remove_outliers(data: List[float], threshold: float) -> List[float]:
    return [x for x in data if x <= threshold]


def train_test_split(data: List[float], ratio: float = 0.8) -> Tuple[List[float], List[float]]:
    split_index = int(len(data) * ratio)
    train = data[:split_index]
    test = data[split_index:]
    return train, test


def encode_labels(labels: List[str]) -> Dict[str, int]:
    unique_labels = sorted(list(set(labels)))
    return {label: i for i, label in enumerate(unique_labels)}


if __name__ == "__main__":

    numbers = [10.0, 20.0, 30.0, 200.0] 
    cities = ["Madinah", "Riyadh", "Madinah", "Jeddah"]

    print("1) Statistics:", calculate_statistics(numbers))
    
    clean_numbers = remove_outliers(numbers, 100.0)
    print("2) Without Outliers:", clean_numbers)
    
    print("3) Normalized:", normalize_data(clean_numbers))
    
    train, test = train_test_split(numbers, 0.75)
    print(f"4) Split -> Train: {train}, Test: {test}")
    
    print("5) Encoded Labels:", encode_labels(cities))
    
print("************************************************ task 2 *********************************************")
import pandas as pd

raw = {
    "product": ["Widget A", "Widget B", "Widget C"],
    "price": ["$1,234.50", "$567.89", "$2,345.00"],
    "quantity": [10, 5, None],
}

df = pd.DataFrame(raw)

df['price'] = df['price'].apply(lambda x: float(x.replace('$', '').replace(',', '')))

df['quantity'] = df['quantity'].fillna(0)

df['total'] = df['price'] * df['quantity']

df['price_category'] = df['price'].apply(lambda x: 'low' if x < 1000 else ('med' if x < 2000 else 'high'))

print(df)
print("************************************************ task 3 *********************************************")
students = {
    "S001": {
        "name": "Alice Chen",
        "courses": {
            "CS101": {"grade": 92, "credits": 3},
            "MATH201": {"grade": 88, "credits": 4},
            "AI301": {"grade": 95, "credits": 3},
        },
        "advisor": "Dr. Smith",
    },
    "S002": {
        "name": "Bob Lee",
        "courses": {
            "CS101": {"grade": 85, "credits": 3},
            "MATH201": {"grade": 90, "credits": 4},
        },
        "advisor": "Dr. Patel",
    },
}

alice_ai_grade = students["S001"]["courses"]["AI301"]["grade"]
print(f"Alice AI301 Grade: {alice_ai_grade}")

bob_courses = students["S002"]["courses"]
bob_weighted_sum = sum(c["grade"] * c["credits"] for c in bob_courses.values())
bob_total_credits = sum(c["credits"] for c in bob_courses.values())
bob_gpa = bob_weighted_sum / bob_total_credits
print(f"Bob GPA: {bob_gpa:.2f}")

cs101_students = [s["name"] for s in students.values() if "CS101" in s["courses"]]
print(f"Students in CS101: {cs101_students}")

all_grades = []
for s in students.values():
    for c in s["courses"].values():
        all_grades.append(c["grade"])
avg_grade = sum(all_grades) / len(all_grades)
print(f"Average Grade: {avg_grade:.2f}")

gpas = {}
for sid, s in students.items():
    w_sum = sum(c["grade"] * c["credits"] for c in s["courses"].values())
    t_credits = sum(c["credits"] for c in s["courses"].values())
    gpas[s["name"]] = w_sum / t_credits

top_student = max(gpas, key=gpas.get)
print(f"Student with highest GPA: {top_student} ({gpas[top_student]:.2f})")
print("************************************************ task 4 *********************************************")
import json
from pathlib import Path

config_path = Path("config.json")

# تأكد من وجود الملف أولاً لتجنب الخطأ
if not config_path.exists():
    with open(config_path, "w") as f:
        json.dump({"learning_rate": 0.01, "epochs": 50, "batch_size": 32}, f)

with open(config_path, "r") as f:
    config = json.load(f)

print(f"Learning Rate: {config['learning_rate']}")
print(f"Epochs: {config['epochs']}")
print(f"Batch Size: {config['batch_size']}")

results = {
    "final_loss": 0.045,
    "accuracy": 0.982,
    "status": "completed",
    "config_used": config
}

results_path = Path("results.json")
with open(results_path, "w") as f:
    json.dump(results, f, indent=4)

print(f"Results saved to {results_path.absolute()}")
print("************************************************ task 5 *********************************************")
```

    *****************************************************************************************************
     نتائج الفئة 
    المتوسط: 3.0
    أعلى قيمة: 5
    
    --- نتائج الفئة B ---
    المتوسط: 20.0
    أعلى قيمة: 30
    ************************************************ task 1 *********************************************
    1) Statistics: {'mean': 65.0, 'max': 200.0, 'min': 10.0}
    2) Without Outliers: [10.0, 20.0, 30.0]
    3) Normalized: [0.0, 0.5, 1.0]
    4) Split -> Train: [10.0, 20.0, 30.0], Test: [200.0]
    5) Encoded Labels: {'Jeddah': 0, 'Madinah': 1, 'Riyadh': 2}
    ************************************************ task 2 *********************************************
        product    price  quantity     total price_category
    0  Widget A  1234.50      10.0  12345.00            med
    1  Widget B   567.89       5.0   2839.45            low
    2  Widget C  2345.00       0.0      0.00           high
    ************************************************ task 3 *********************************************
    Alice AI301 Grade: 95
    Bob GPA: 87.86
    Students in CS101: ['Alice Chen', 'Bob Lee']
    Average Grade: 90.00
    Student with highest GPA: Alice Chen (91.30)
    ************************************************ task 4 *********************************************
    Learning Rate: 0.01
    Epochs: 50
    Batch Size: 32
    Results saved to /Users/owais/results.json
    ************************************************ task 5 *********************************************



```python

```
