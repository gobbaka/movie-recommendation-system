# Movie Recommendation System

This project is a simple AI-based movie recommendation system built using Python and Scikit-learn.

The system recommends movies based on similarity between movie descriptions.

## How it works
The movie overview text is converted into numerical vectors using CountVectorizer.  
Then cosine similarity is used to calculate how similar movies are to each other.

When a movie name is given as input, the system finds the most similar movies and recommends them.

## Technologies Used
Python  
Pandas  
Scikit-learn  
Natural Language Processing (NLP)

## Example Output
Input: Avatar

Recommended movies:
Beowulf  
Apollo 18  
Tears of the Sun  
The American  
Aliens vs Predator: Requiem