# freight-rate-ml-assessment

Run instructions:

1. Clone this repository into local machine.
2. Open terminal inside the folder "freight-rate-ml-assessment"
3. Run the commands
   `uv venv` ,
   `venv\Scripts\activate` ,
   `uv pip install -r requirements.txt`
   4.The above commands will install a virtual environment inside the folder.
4. Open the notebook "freight_rate_prediction.ipynb"
5. select the venv as kernel.
6. Run all cells. The notebook will generate two outputs : "december_predictions.csv" , "validation_predictions.csv"
7. These are my outputs. "validation_predictions.csv" contains predicted_rate values for all load_id in validation.csv . "december_predictions.csv" contains predicted_rate values for all rows in december-chart-inputs.csv
8. after the notebook run is completed, run the below command:
   `python score.py --predictions validation_predictions.csv --december-predictions december_predictions.csv`
9. This will create scorer_results\candidate_december.png
10. I already included the output files in my repo, you can refer to those also.
