# A Data-Driven Approach to Music Representation Using Musical Alphabets for Song Learning

**Author:** Anunay Kanoje

**Project type:** Individual Academic Project

**Institution:** IISER Tirupati

**Dataset:** 60 manually curated songs

**Status:** Academic prototype


## Overview

In this work, we examine ways in which music may be symbolized through
the use of symbolic sequences of musical notes such as `C4`,`C#4`,`D4`etc which get assigned numeric codes to facilitate measurement.

It includes feature engineering, a rule-based method for difficulty rating,recommendation of songs based on cosine similarity, and a notebook-based search mechanism for songs. This general idea is to investigate if there exists some way for organized song-based learning.

> **Scope:** This is a symbolic note sequence project. It neither
> performs audio transcription nor does it generate notes from
> recordings.

## Motivation

The concept originated from my experience with music learning and playing of instruments, especially the guitar. I observed that the beginners may face challenges in accessing song-learning resources as well as understanding the connection between musical notes in different instruments.

I studied if the song could be represented in a systematic and data-driven way, so that its features could be analyzed and used for song learning and discovery.

## Project workflow

1.  Curation of song metadata and symbolic note sequences.
2.  Formatting validation of note sequence and consolidation of datasets.
3.  Translation of musical notes to numerical pitch values.
4.  Extraction of features depicting properties of melody.
5.  Normalisation of extracted features and difficulty calculation.
6.  Comparing predicted difficulty categories with manual categories.
7.  Recommendations of similar songs based on cosine similarity.
8.  Search for songs, study song metadata and extract note

## Dataset

This project uses two manually prepared CSV files:

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `metadata.csv`                      Song metadata, including song ID,
                                      name, category, genre, original
                                      key, tempo, time signature, and
                                      manually assigned difficulty

  `notes.csv`                         Symbolic musical note sequence for
                                      each song, linked through `song_id`
  -----------------------------------------------------------------------

The dataset has **60 songs**. Each melody sequence is encoded as hyphen-separated notes along with their octaves as numbers, for example:

``` text
C4-D4-E4-F4-G4-A4-B4-C5
```

Notebook combines the two tables through `song_id` and checks the sequences based on the expected note structure.

## Numerical note representation

In order to transform note sequences into numerical form, the
notebook translates musical notes into MIDI pitch numbers.
For instance, middle C (`C4`) is assigned the number `60`.

The above-mentioned numerical notation allows us to calculate
pitch differences and other sequence metrics.

## Feature engineering

These features are extracted from each song in the project:

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  `total_notes`                       Number of notes in the sequence

  `pitch_range`                       Difference between the highest and
                                      lowest numerical pitches

  `avg_interval`                      Mean absolute pitch difference
                                      between consecutive notes

  `sharp_ratio`                       Proportion of notes represented
                                      with sharp symbols

  `stepwise_ratio`                    Proportion of consecutive note
                                      movements treated as stepwise in
                                      the notebook
  -----------------------------------------------------------------------

Tempo is also normalised and incorporated into the similarity-based
recommendation module.

These features form an easy-to-use numerical representation of chosen
melodic features. They do not describe all aspects of music complexity
such as rhythmic difficulty, finger work, instrumental skills, or performance circumstances.

## Difficulty-scoring approach

Two feature-based scoring systems have been developed through the notebook. The selected features have been normalized through Min-Max normalization to be able to contribute on a comparable scale.

### Baseline model --- Version 1

The initial scoring approach combines the average interval, pitch range, and sharp ratio:

``` python
difficulty_score_v1 = (
    0.50 * avg_interval_norm
    + 0.30 * pitch_range_norm
    + 0.20 * sharp_ratio_norm
)
```

### Revised model --- Version 2

The revised approach adds stepwise movement, with a higher stepwise
ratio reducing the difficulty score:

``` python
difficulty_score_v2 = (
    0.40 * avg_interval_norm
    + 0.25 * pitch_range_norm
    + 0.15 * sharp_ratio_norm
    + 0.20 * (1 - stepwise_norm)
)
```

The notebook then divides the difficulty level scores into three groups based on the output using `pandas.qcut`, labelled as **Beginner**, **Intermediate**, and **Advanced**.

### Evaluation

Then comparison is made between the categories predicted and the manually determined difficulty level of the dataset.

  Scoring version      Agreement with manual labels
  -----------------  ------------------------------
  Version 1                                  36.67%

  Version 2                                  53.33%

The revised scoring approach demonstrates more agreement for this dataset. This is based on agreement with subjective manual annotations,
and not accuracy compared to independently validated ground truth.
The dataset is small, and the scoring parameters and labels have
not been tested on an independent validation set.

## Exploratory data analysis

The notebook includes visual analysis of:

-   Difficulty-score distribution
-   Average interval versus difficulty score
-   Stepwise ratio versus difficulty score
-   Number of songs in each predicted difficulty category
-   Songs with the lowest and highest calculated difficulty scores

These plots are used to inspect the behaviour of the engineered features
and scoring approach.

## Similarity-based song recommendations

The recommendation system uses cosine similarity over five normalised
features:

-   `tempo_norm`
-   `avg_interval_norm`
-   `pitch_range_norm`
-   `sharp_ratio_norm`
-   `stepwise_norm`

Similarity matrix is computed on all the songs. Based on the song name,
the notebook suggests similar songs.

It is an example of feature based similarity technique. It makes comparison on basis of numerical features rather than doing audio analysis.

## Song search and note retrieval

The notebook includes functions to:

-   Search for songs using complete or partial names.
-   Display predicted difficulty, tempo, and difficulty score.
-   Retrieve a selected song's symbolic note sequence.
-   Format long note sequences into smaller readable chunks.
-   Filter songs by predicted difficulty category.

A simple interactive, text-based search interface is also included in
the notebook.

## Technologies used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   Google Colab / Jupyter Notebook

## Repository structure

``` text
music-representation-using-musical-alphabets/
├── README.md
├── requirements.txt
├── notebooks/
│   └── Music_Project.ipynb
├── data/
│   ├── metadata.csv
│   └── notes.csv
└── outputs/
    └── final_music_dataset.csv
```

This is the structure that would define the repository as recommended.
Make sure you include the input and output files where redistribution of these files is allowed. In the event that the song notes cannot be redistributed, then include a sample.

## Running the notebook

1.  Clone or download the repository.
2.  Install the required Python libraries.
3.  Open `notebooks/Music_Project.ipynb` using Jupyter Notebook or Google Colab.
4.  Put `metadata.csv` and `notes.csv` in the correct data folder.
5.  Making sure to change the dataset path in the notebook to fit for the system.
6.  Execute the notebook cells one by one.

## Limitations

-   Only 60 songs have been manually curated for the dataset.
-   The manual difficulty labels are subjective and provided by the
project author.
-   The scoring algorithm is based on selected melody features and not on all aspects of music difficulty.
-   The agreement with manual labels does not provide independent
validation or generalisation.
-   The recommendations are provided based on feature similarity
and not on audio or listener preference.
-   The current system is notebook-based and not an actual application.
-   The project does not transcribe audio to notes or provide any instrument-specific visualization.

## Future work

Potential extensions could be made by:

-   Increasing the song database through more variety.
-   Enhancing the difficulty algorithm and validating it with other learners.
-   Adding rhythm and other musical components.
-   Improving the personalisation of song recommendation.
-   Providing instrument-specific visualisations, e.g. fretboard position of guitar strings or piano keys.
-   Creating an interactive beginner learning platform through songs.

These are some potential extensions and do not include existing
features of the prototype yet.

## Acknowledgement

This project is developed as an independent academic project within the framework of Professional Master's Program in Data Science and Artificial Intelligence at IISER Tirupati.