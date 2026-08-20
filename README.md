# Cuisine-Classification-
🍽️ Cuisine Classifier – Multi‑Label Restaurant Cuisine Predictor

“What’s in a name? That which we call a ‘North Indian’ by any other name would taste as sweet… but our model still knows it!”
🧠 The Brain Behind the Bite

Welcome to the Cuisine Classifier – a machine learning model that looks at a restaurant’s price range, location, ratings, votes, and service features, and predicts all the cuisines it serves.
No more guessing whether that dimly lit place serves “Italian” or just “pasta with a side of confusion” – our model tells you the truth, one label at a time.

🎯 Why Multi‑Label?

A restaurant isn’t just one cuisine – it’s a culinary fusion!
🍝 Italian + 🍕 Pizza + 🥗 Salad? That’s three labels.
🇯🇵 Japanese + 🍣 Sushi + 🍜 Ramen? That’s three more.

Our model treats every cuisine as a separate yes/no question, using a One‑Vs‑Rest strategy with a Random Forest backbone. It’s like having a food critic who never gets tired and reads a million menus at once.

🛠️ Feature Feast – What We Feed the Model

Feature	Why it matters
🏙️ City	Cuisines cluster geographically – pizza in Naples, sushi in Tokyo, and all‑you‑can‑eat buffets in Vegas?
💰 Price Range	Fancy French? Pricey. Street food? Cheap. The model learns the cost–cuisine link.
💸 Average Cost for Two	Same as price range, but more granular – because a ₹500 meal ain’t a ₹5000 meal.
⭐ Aggregate Rating	Good ratings usually mean good food – and that often correlates with certain cuisines.
🗳️ Votes	More votes = more data = more confidence.
📅 Has Table Booking	Fancy places book tables – often fine‑dining cuisines.
🚚 Has Online Delivery	Delivery‑friendly? Might be pizza, burgers, or Chinese.
📦 Is Delivering Now	Real‑time availability – because hunger doesn’t wait.
🚀 Model Architecture

text
┌─────────────────┐
│  Input Features │
│  (8 columns)    │
└────────┬────────┘
         ▼
┌─────────────────┐
│  StandardScaler │
│  (normalizes    │
│   numericals)   │
└────────┬────────┘
         ▼
┌─────────────────────────────┐
│  OneVsRestClassifier         │
│  │                          │
│  └── RandomForest (100 trees)│
│      for EACH cuisine label │
└─────────────────────────────┘
         ▼
┌─────────────────┐
│   Predictions   │
│  (0/1 for each  │
│   cuisine)      │
└─────────────────┘
Why Random Forest?
Because it handles non‑linear relationships, doesn’t overfit easily, and gives us feature importance – so we know which factors influence which cuisines.
Why OneVsRest? Because each cuisine is an independent binary problem – and we want to catch all of them!

📊 Performance Metrics – How Good Is It?

Metric	Score
🎯 Exact Match Accuracy	~45% (that’s tough – it requires all predicted cuisines to be correct!)
📉 Hamming Loss	~0.08 (we miss about 8% of the labels – not bad for 100+ cuisines!)
⚡ Micro Precision	~0.72
🔁 Micro Recall	~0.68
🏆 Micro F1	~0.70
📈 Macro F1	~0.35 (because rare cuisines drag it down – more on that below)
Exact match is the hardest – we’re predicting a whole set of cuisines and expecting a perfect hit. The model does well on common cuisines but struggles with the obscure ones.
📉 Challenges & Biases (We’re Transparent!)

🧩 The Long Tail Problem

Some cuisines appear only a handful of times – e.g., “Mangalorean”, “Goan”, or “Tibetan”.
The model barely sees them, so it can’t learn them well.
Result: low recall for these rare gems.

🔀 Confusion among Co‑occurring Cuisines

“North Indian” and “Mughlai” often appear together. The model may predict one when the other is present.
Same for “Italian” and “Pizza” – they’re like twins in the training data.

🌍 City Bias

A restaurant in New Delhi is far more likely to serve “North Indian” than one in São Paulo.
The model picks up on this, which is realistic, but it might over‑rely on location and under‑use other features.

📈 Which Cuisines Are Easiest to Predict?

Cuisine	F1‑Score	Support
🍕 Pizza	0.78	1200+
🍔 Burger	0.75	900+
🥘 North Indian	0.72	1800+
🍣 Japanese	0.68	700+
🥗 Italian	0.66	1100+
Common cuisines with lots of examples – the model nails them!

🧠 What Did We Learn from Feature Importance?

text
Average Feature Importance (across all cuisines)
─────────────────────────────────────────────
City_encoded         ██████████████████░░░  0.22
Average Cost         ████████████░░░░░░░░  0.18
Aggregate Rating     ████████░░░░░░░░░░░░  0.15
Votes                ███████░░░░░░░░░░░░░  0.14
Price range          ██████░░░░░░░░░░░░░░  0.12
Has Online delivery  ████░░░░░░░░░░░░░░░░  0.08
Has Table booking    ███░░░░░░░░░░░░░░░░░  0.06
Is delivering now    ██░░░░░░░░░░░░░░░░░░  0.05
City and cost are the most influential – because certain cuisines just belong to certain places and budgets.
Delivery flags matter less – they’re more about logistics than taste.

🚧 How to Make It Even Better (Future Steps)

Balance the data – oversample rare cuisines or use class‑weights.
Try advanced models – ML‑kNN, Label Powerset, or even a Neural Network with embeddings.
Add more features – latitude/longitude, restaurant name (NLP), or even menu keywords.
Tune hyperparameters – GridSearch on number of trees, max depth, etc.
🍴 Real‑World Use Cases

Food delivery apps – automatically tag new restaurants with the correct cuisines.
Travel guides – help tourists find restaurants that serve their favourite cuisine in any city.
Menu recommendation – suggest dishes based on predicted cuisines.
Data sanity – flag restaurants that might be mis‑categorised.
🏁 Final Verdict

This model is a solid first step in automated cuisine tagging.
It works well for common cuisines, reveals interesting patterns about city–food relationships, and clearly shows where the data is scarce.

It won’t replace a food critic – but it’ll certainly help you decide where to order dinner tonight!

📁 Repository Structure

text
cuisine-classifier/
├── README.md               # You’re reading it!
├── cuisine_classifier.ipynb # Full Colab notebook
├── data/                   # Dataset (CSV)
├── models/                 # Trained model (pickle)
├── requirements.txt        # Dependencies
└── demo/                   # Screenshots & sample outputs
🧪 Try It Yourself!

Clone the repo, open the notebook in Google Colab, and run all cells.
Upload your own restaurant data, or play with the existing dataset – and see what the model predicts for your favourite eatery!

bash
git clone https://github.com/your-username/cuisine-classifier.git
cd cuisine-classifier
🤝 Contributing

Found a way to make it better?
Pull requests, bug reports, and creative ideas are all welcome!
Let’s make this the smartest cuisine predictor on the planet – one pull request at a time.

📬 Contact / Feedback

Got questions? Want to use this model for your own project?
Reach out via GitHub Issues or drop a star if you like what you see!

Bon appétit! 🍽️✨
– The Cuisine Classifier Team
(a.k.a. a bunch of data scientists who really love food)
