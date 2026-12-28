# SMP AI Coach

ML model predicting daily step goals from sleep, water and bench data, with GPT-40 coaching messages.

## How it works 
- pr2.py loads smp_log.csv and trains a RandomForestClassifier
- Features: sleep_hr, water_glasses, bench_kg
- Target: whether steps reached 10,000
- The model predicts HIT or MISS with a confidence score
- pr1.py sends the prediction to GPT-40 for a direct, 2-sentence coaching message

## Setup
1. Install dependencies: pip install -r requirements.txt
2. Create a .env fle with OPEN_API_KEY=your_key
3. Add your own smp_log.csv with sleep_hr, water_glasses, bench_kg and steps columns
4. Run: python pr2.py

## Stack 
Python, pandas, scikit-learn, OpenAI GPT-40