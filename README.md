# Retail Order Value Prediction

This project prepares number and category details, then predicts the value of a retail order. It uses made-up retail data for practice, not real customer records.

## What this project does

- Fills missing number values and scales them.
- Fills missing category values and turns categories into model-ready columns.
- Trains a model to predict `OrderValue`.
- Checks the model on data it did not train on.

## Project files

- `Retail_Order_Value_Prediction.ipynb` — steps, code, and results.
- `retail_customer_orders_practice.csv` — the practice data.
- `results.png` — model scores from the test data.
- `workflow_diagram.png` — a simple view of the project steps.

## Run it

1. Install Python.
2. Run `pip install -r requirements.txt`.
3. Open the notebook in Jupyter.
4. Run each cell from top to bottom. Keep the CSV beside the notebook.

## Test results

| MAE | RMSE | R-squared |
| ---: | ---: | ---: |
| 970.88 | 1,598.63 | 0.928 |

Lower MAE and RMSE are better. R-squared closer to 1 is better. These scores are examples from this practice data, not a promise of results on other data.

![Test results](results.png)

![Project workflow](workflow_diagram.png)
