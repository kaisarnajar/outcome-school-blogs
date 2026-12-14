# Hyperparameter tuning

> **Step 2: Deep Learning and Neural Networks** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/hyperparameter-tuning)

## TL;DR
Hyperparameter tuning is finding the combination of settings, fixed before training, that gives the best-performing model. We score each candidate on a validation set (or with cross-validation) and search with Grid Search, Random Search, Bayesian Optimization or Hyperband. The goal is the sweet spot between underfitting and overfitting.

## Key Concepts
- **Parameter** — value the model learns from data during training (e.g. weight and bias in `price = weight * size + bias`); starts random and is adjusted automatically. We do not touch it.
- **Hyperparameter** — value we set before training; "hyper" = above. It controls how the model learns its parameters. Analogy: in baking, the ingredients mixing is the parameters; oven temperature and baking time are hyperparameters. Wrong ones burn or undercook the model.
- **Training set** — data the model learns from.
- **Validation set** — data never trained on; used only to score hyperparameters on unseen data.
- **Cross-validation** — split data into equal parts (e.g. 5), train on 4, validate on the 5th, rotate, average the scores.
- **Overfitting / underfitting** — memorizing training data and failing on new data / too simple to learn even the training data.
- **Early stopping** — stop a clearly bad combination after a little training.
- **Curse of dimensionality** — number of combinations explodes as hyperparameters are added.

## How It Works

### Parameters vs Hyperparameters
| Parameters | Hyperparameters |
|---|---|
| Learned by the model from data | Set by us before training |
| Adjusted automatically | Adjusted manually or with a search method |
| e.g. weights and bias | e.g. learning rate, batch size, epochs |
| Change during training | Fixed during one training run |
| Not controlled directly | Fully controlled by us |

### Common hyperparameters
- **Learning rate** — step size when adjusting parameters; too high: jumps around and never settles; too low: learns very slowly.
- **Batch size** — examples seen before one parameter update.
- **Epochs** — passes over the entire training data.
- **Number of layers** — more layers can learn more complex patterns.
- **Neurons per layer** — small units each doing a small calculation and passing it forward.
- **Regularization strength** — how much we stop the model from memorizing, so it learns the general pattern.
- The right ones depend on the model type.

### Validation set and cross-validation
- Train on the training set, score on the validation set; the best validation score wins.
- A single validation split can depend on luck (easy or hard by chance), so use cross-validation: 5-fold means 5 rounds, each with a different fold as validation, then average. Every part gets a turn as validation.

### Link to overfitting and underfitting
- Too many layers or epochs can cause overfitting; too few cause underfitting; a bad learning rate can cause either.
- On a gentle curve: underfit = flat line missing the pattern; good fit = follows the gentle shape; overfit = wiggly, touches almost every point.
- Tuning seeks the balance in the middle; the validation set is the tool to find it.

### Search methods
- **Grid Search** — list values per hyperparameter and try every combination. Example: learning rate 0.1, 0.01 x batch size 16, 32 = 4 combinations.
  - Pro: simple, misses nothing in the list.
  - Con: very slow with many hyperparameters; 5 hyperparameters x 5 values is over 3,000 combinations (curse of dimensionality).
- **Random Search** — try a fixed number of random combinations (e.g. 20) and keep the best. Works because usually only a few hyperparameters really matter, and random points explore more distinct values of those instead of repeating grid values.
  - Pro: much faster, good results with far fewer tries.
  - Con: random, so may miss the best combination by chance.
- **Bayesian Optimization** — remembers past results and uses them to choose the next try (e.g. small learning rates doing well, so focus there). Analogy: a smart person notices which streets have good food and explores those, instead of trying restaurants at random.
  - Pro: finds good settings in fewer tries.
  - Con: more complex to set up; tries are sequential, so hard to run in parallel.
- **Hyperband** — built on early stopping: give a little training to many combinations, keep only the best, give them more, repeat.
  - Pro: very efficient in time and compute.
  - Con: a slow starter that would become good can be dropped too early.

### Comparison
| Method | How it works | Speed | Learns from past | Best for |
|---|---|---|---|---|
| Grid Search | Every combination | Slow | No | Few hyperparameters, small ranges |
| Random Search | Random combinations | Faster | No | Many hyperparameters, quick exploration |
| Bayesian Optimization | Past results guide next try | Efficient in tries | Yes | Expensive tries |
| Hyperband | Drops weak ones early | Very efficient | Partly | Slow, costly training |

Choice depends on the number of hyperparameters and the time and compute available.

### Code: GridSearchCV
```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestClassifier

param_grid = {"n_estimators": [50, 100], "max_depth": [5, 10]}
model = RandomForestClassifier()
grid = GridSearchCV(model, param_grid, cv=5)   # 5-fold CV per combination
grid.fit(X_train, y_train)
print(grid.best_params_)
```
- `n_estimators` = number of trees; `max_depth` = how deep each tree grows; 2 x 2 = 4 combinations, each cross-validated 5 times.
- `fit` tries all combinations; `best_params_` is the best by validation score.

### Best practices
- Start with Random Search to find promising ranges.
- Tune important hyperparameters first (for neural nets, usually the learning rate).
- Always use a validation set or cross-validation, never the training score.
- Keep a separate test set untouched during tuning for an honest final check.
- Search a wide range first, then narrow into the good area.
- Use early stopping when training is slow.

### Real-world use
- Used in most ML systems (recommenders, spam detection, price prediction, image recognition) to squeeze out accuracy.
- Large companies run thousands of combinations in parallel on many machines; cloud tools automate it.
- Often the step that gives a small project its last boost.

## Diagram(s)

### 5-fold cross-validation and choosing a search method
```mermaid
flowchart TD
    A["Pick hyperparameter combination"] --> B["Split data into 5 folds"]
    B --> C["Train on 4 folds<br/>Validate on 1 fold"]
    C --> D["Rotate validation fold<br/>5 rounds"]
    D --> E["Average validation score"]
    E --> F{"Best so far?"}
    F -->|"yes"| G["Keep combination"]
    F -->|"no"| H["Next combination"]
    H --> A
    G --> I["Final check on untouched test set"]
```

### Search methods at a glance
```mermaid
mindmap
  root(("Hyperparameter search"))
    ["Grid Search"]
      ["All combinations"]
      ["Slow, curse of dimensionality"]
    ["Random Search"]
      ["Fixed random tries"]
      ["Fast, may miss best"]
    ["Bayesian Optimization"]
      ["Learns from past tries"]
      ["Sequential, complex"]
    ["Hyperband"]
      ["Early stopping"]
      ["May drop slow starters"]
```

## Trade-offs & Pitfalls
- Grid Search explodes with many hyperparameters; Random Search can miss the optimum; Bayesian is complex and hard to parallelize; Hyperband may kill late bloomers.
- Judging by the training score is misleading because overfitting inflates it.
- The validation set is reused many times to pick winners, so a separate untouched test set is needed for an honest final score.
- A single validation split can mislead by luck.

## Key Takeaways
- Parameters are learned from data; hyperparameters are set by us before training.
- Score hyperparameters on a validation set or cross-validation, never on the training score.
- Tuning aims for the balance between underfitting and overfitting.
- Grid Search is exhaustive but suffers the curse of dimensionality; Random Search is faster and often enough.
- Bayesian Optimization learns from past tries; Hyperband drops weak combinations early.
- Start with Random Search over a wide range, then narrow; tune the learning rate first in neural networks.
- Keep a final test set untouched during tuning.
- The learning rate is a hyperparameter; weights and bias are parameters.
