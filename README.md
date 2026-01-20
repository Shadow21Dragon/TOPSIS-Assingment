# TOPSIS Assignment

## Introduction
TOPSIS (Technique for Order Preference by Similarity to Ideal Solution) is a multi-criteria decision-making method used to rank alternatives based on their distance from the ideal best and ideal worst solutions.

This project implements TOPSIS using Python as a command-line program.

---

## Input Format

The input file must be a CSV file containing:
- First column → Alternatives (names)
- Remaining columns → Numeric criteria values

Example input file:

| Model | Price | Storage | Camera | Battery |
|------|-------|---------|--------|---------|
| A    | 250   | 64      | 12     | 3000 |
| B    | 200   | 32      | 8      | 2500 |
| C    | 300   | 128     | 16     | 3500 |
| D    | 275   | 64      | 12     | 3300 |

---

## Command Line Usage

The program is executed using the following command:

```bash
python topsis.py <InputDataFile> <Weights> <Impacts> <OutputFile>
python topsis.py data.csv "1,1,1,1" "+,+,+,+" output-result.csv
## Methodology

### Step 1: Normalization

Each value is normalized using:

R_ij = x_ij / sqrt(sum(x_ij²))

---

### Step 2: Weighted Normalized Matrix

Each normalized value is multiplied by its corresponding weight:

V_ij = R_ij × W_j

---

### Step 3: Ideal Best and Ideal Worst

For benefit criteria (+):
- Ideal best = maximum value  
- Ideal worst = minimum value  

For cost criteria (-):
- Ideal best = minimum value  
- Ideal worst = maximum value  

---

### Step 4: Distance Calculation

Distance from ideal best:

S_i+ = sqrt(sum(V_ij − V_j+)²)

Distance from ideal worst:

S_i− = sqrt(sum(V_ij − V_j−)²)

---

### Step 5: TOPSIS Score

The TOPSIS score is calculated as:

C_i = S_i− / (S_i+ + S_i−)

Higher score indicates a better alternative.

---

## Result Table

The output file contains the TOPSIS score and rank for each alternative.

| Model | Topsis Score | Rank |
|------|-------------|------|
| A | 0.3893 | 3 |
| B | 0.0000 | 4 |
| C | 1.0000 | 1 |
| D | 0.4254 | 2 |

---

## Result Interpretation

- Alternative **C** has the highest TOPSIS score and is ranked 1 (best choice).  
- Alternative **B** has the lowest TOPSIS score and is ranked 4 (worst choice).  

---

## Result Graph (Explanation)

A bar graph can be plotted with:
- X-axis → Alternatives  
- Y-axis → TOPSIS Score  

Higher bars indicate better alternatives.

---

## Error Handling

The program performs the following validations:
- Correct number of command line parameters  
- Input file existence  
- Minimum three columns in input file  
- Numeric values from second column onwards  
- Equal number of weights, impacts and criteria  
- Impacts must be either '+' or '-'  

---

## Author

Name: Nitish  
Course: Predictive Analytics  
Assignment: TOPSIS Implementation  


