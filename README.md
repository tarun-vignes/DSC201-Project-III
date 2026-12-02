# DSC201 Project III

Predicting Animal Rabies Cases in the United States

The [notebook](notebooks/DSC201_Final_Project.ipynb) contains the code and explanations copied from Colab in small cells. It downloads the official CDC export, checks reporting flags, cleans the data, and selects seven inputs. Model training has not started; Parts C–G remain separate sections for later work.

Source: [CDC surveillance dataset](https://data.cdc.gov/NNDSS/NNDSS-TABLE-1CC-Rabies-Animal-to-Rabies-Human/9976-4iqj/about_data).

Install requirements.txt and run the notebook from top to bottom. It also works in Colab. Run from the repository root to save data in the project's data folders. Original and processed files are recreated by the notebook; Colab runtime files are temporary.

The inspected export has 3,640 rows and 23 columns for 2021. Cleaning produced 2,273 complete rows with seven inputs: week, latitude, longitude, three earlier weekly case counts, and a prior four-week mean. Reporting gaps remain distinct from zero reported cases. The notebook explains limited geographic coverage and the week-7 reporting warning.

Future work compares Linear Regression, Random Forest, XGBoost, and SVR with and without PCA (95% variance), using RMSE, MAPE, and R². Evaluation must respect time order. Scaling and PCA must use training data only. Zero targets require an explicit MAPE policy. CDC revisions limit claims about real-time prediction, and associations do not prove causes.

The source modules, tests, results, and presentation folders are placeholders for later stages.
