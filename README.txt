Machine Learning-Based Insider Threat Detection
Sammy Noman      
Dataset: CMU CERT Insider Threat Dataset r4.2

=====================================================================
FILES IN THIS SUBMISSION
=====================================================================
Dataset_understaning_Sammy_Noman_NB1.ipynb   Notebook 1: builds the features and labels from the raw logs
Model_training_Sammy_Noman2_NB2.ipynb        Notebook 2: trains and evaluates the four models
user_features_labeled.csv                    Output of Notebook 1 (1,000 users x 27 columns, includes the label)
Report (.docx)                               Written report

Notebook 2 only needs user_features_labeled.csv, so it can be run on its own (Option A).
Notebook 1 is only needed to reproduce that CSV from the raw CERT files (Option B).


=====================================================================
OPTION A: RUN NOTEBOOK 2 ONLY
=====================================================================
1. Put these two files in the SAME folder:
      Model_training_Sammy_Noman2_NB2.ipynb
      user_features_labeled.csv

2. Jupyter, Anaconda or VS Code, started from that folder.

3. The path is set in the third cell (comment: "#Define dataset location") and is already:
      data_location = Path(".")        # "." = the folder the notebook is in
   Nothing needs to change if the CSV is next to the notebook.
   If the CSV is somewhere else, put its folder here, for example:
      data_location = Path(r"C:\Users\[user]\Downloads\insider_threat")   # Windows
      data_location = Path("/Users/[user]/insider_threat")                # Mac / Linux

4. Run:  Kernel -> Restart & Run All   (VS Code: Restart, then Run All)

=====================================================================
OPTION B: RUN NOTEBOOK 1, THEN NOTEBOOK 2
=====================================================================
Notebook 1 reads about 28 million web-log rows plus email, file, device, logon and psychometric
logs. Expect a long run time and several GB of RAM. Use a computer with plenty of memory.

1. Download the CERT r4.2 dataset
   (https://kilthub.cmu.edu/articles/dataset/Insider_Threat_Test_Dataset/12841247)
   with its answers files, and arrange them like this:

      <any folder>/
          r4.2/        logon.csv, device.csv, file.csv, http.csv, email.csv, psychometric.csv
          answers/
              r4.2-1/  (answer files for scenario 1)
              r4.2-2/
              r4.2-3/

2. Open Dataset_understaning_Sammy_Noman_NB1.ipynb. ALL PATHS ARE SET IN ONE PLACE: the second
   cell (comment: "# 2. Defining dataset locations"). Edit these three lines:

      Data_location = Path(r"F:\Dataset for Internal Threat Project ML\r4.2")    # raw files folder (r4.2)
      Answer_path   = Path(r"F:\Dataset for Internal Threat Project ML\answers") # answers folder
      OUTPUT_DIR    = Path(".")      # where the two output CSVs are saved ("." = notebook folder)

   Examples:
      Windows:   Data_location = Path(r"C:\data\CERT\r4.2")
      Mac/Linux: Data_location = Path("/Users/[user]/CERT/r4.2")

3. Run:  Kernel -> Restart & Run All
