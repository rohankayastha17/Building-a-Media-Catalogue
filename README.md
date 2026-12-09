# Media Catalogue System

## Overview

The Media Catalogue System is a Python-based application that allows users to organize and manage different types of media, including movies and TV series.

The project demonstrates object-oriented programming (OOP) concepts such as inheritance, polymorphism, custom exceptions, encapsulation, and method overriding.

## Features

- **Movie Management:** Create movie objects with titles, release years, directors, and durations.
- **TV Series Management:** Create TV series objects with titles, release years, directors, average episode durations, seasons, and total episodes.
- **Media Catalogue:** Store and organize movies and TV series in one catalogue.
- **Separate Categories:** Display movies and TV series in their own sections.
- **Input Validation:** Prevent invalid media information from being added.
- **Custom Exceptions:** Handle errors when unsupported objects are added to the catalogue.
- **Formatted Output:** Display catalogue contents in an organized format.

## Classes

### 1. MediaError

A custom exception class used to handle errors related to adding unsupported media objects to the catalogue.

### 2. Movie

The parent class representing a movie.

**Attributes:**
- `title` – Movie title.
- `year` – Release year.
- `director` – Movie director.
- `duration` – Movie duration in minutes.

**Validation:**
- Title cannot be empty.
- Year must be 1895 or later.
- Director cannot be empty.
- Duration must be positive.

### 3. TVSeries

A child class that inherits from the `Movie` class.

**Additional Attributes:**
- `seasons` – Number of seasons.
- `total_episodes` – Total number of episodes.

**Validation:**
- Seasons must be 1 or greater.
- Total episodes must be 1 or greater.

### 4. MediaCatalogue

Manages the collection of movie and TV series objects.

**Methods:**
- `add()` – Adds a movie or TV series to the catalogue.
- `get_movies()` – Returns only movie objects.
- `get_tv_series()` – Returns only TV series objects.
- `__str__()` – Displays the catalogue with separate MOVIES and TV SERIES sections.

## Example Usage

```python
catalogue = MediaCatalogue()

movie1 = Movie('The Matrix', 1999, 'The Wachowskis', 136)
movie2 = Movie('Inception', 2010, 'Christopher Nolan', 148)

series1 = TVSeries('Scrubs', 2001, 'Bill Lawrence', 24, 9, 182)
series2 = TVSeries('Breaking Bad', 2008, 'Vince Gilligan', 47, 5, 62)

catalogue.add(movie1)
catalogue.add(movie2)
catalogue.add(series1)
catalogue.add(series2)

print(catalogue)
```

## Example Output

```text
Media Catalogue (4 items):

========= MOVIES ==========
 1. The Matrix (1999) - 136 min, The Wachowskis
 2. Inception (2010) - 148 min, Christopher Nolan
======= TV SERIES ========
 1. Scrubs (2001) - 9 seasons, 182 episodes, 24 min avg, Bill Lawrence
 2. Breaking Bad (2008) - 5 seasons, 62 episodes, 47 min avg, Vince Gilligan
```

## Error Handling

The application uses `try` and `except` blocks to handle errors.

- `ValueError` handles invalid movie or TV series information.
- `MediaError` handles attempts to add unsupported objects to the catalogue.

## Technologies Used

- Python 3
- Object-Oriented Programming
- Custom Exception Handling
- Python Lists and List Comprehensions
- String Formatting

## How to Run

1. Install Python 3.
2. Save the code in a Python file (for example, `media_catalogue.py`).
3. Open a terminal
