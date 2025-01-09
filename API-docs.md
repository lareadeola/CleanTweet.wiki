## API docs

In this page, more detail will be provided about each of the six classes in the library along with their individual methods. For a quick start, you can head over to [Get started](https://github.com/laresamdeola/CleanTweet/wiki/Get-started#get-started) and for examples using each of these classes, you can head over to [Examples](https://github.com/laresamdeola/CleanTweet/wiki/Examples#examples)

## CleanTweet

This is the main class in the CleanTweet library, it is the class for cleaning and other preprocessing techniques for the attached text document. The class currently has three methods: clean(), show_word_collocations(), and remove_curse_words(). This class will be the home for all preprocessing techniques that involves transforming the .txt document for easier feature engineering in the Natural Language Processing (NLP) task pipeline.

### Methods

#### clean(): method to clean the text.
        parameters: 
                  tokenize_method: if set to True, it wil sentence tokenize else it will word tokenize. The default is word tokenize.
        return: the word tokens as a string.

#### show_word_collocations(): method to show the corresponding Word Collocations in the document.
        return: a list of the word collocations.

#### remove_curse_words(): method to remove curse words like 'fuck', 'hell', and 'damn' from the .txt document.
        return: a list of appropriate words in the text/corpus.

## DiagramTweet

The class housing the different methods for creating NLP diagrams/charts for easy analysis and visual inference. This class is built ontop of both NLTK and Matplotlib and acts as an easy wrapper whereby in using the previous two libraries only, you'll need 5 or sometimes ten lines of code, using this class in some instances you'll need only 1 or 2 lines of code.

### Methods

#### word_cloud(): method to draw a wordcloud from a text/document.

        parameters:
                    width: the width of the wordcloud, default is 1400px
                    height: the height of the wordcloud, default is 800px
                    max_words: how many words do you want to appear in the wordcloud, default is 100
                    background_color: the background color of the wordcloud. You can enter the colors or hex codes as a string
                    args: you can pass any other argument that is expected of the Wordcloud library method; as this method is a wrapper for that.
        return: a wordcloud display image

#### frequency_distribution(): method for showing the frequency distribution (amount of times a particular word occurs) in the text/document.
        parameters: 
                   amount: how many words do you want to know their frequency amount? the default is 2. The argument must be an integer and not a float 
                           value.
        return: a frequency distribution image.

#### tabulate(): method for showing the frequency distribution in a tabular format.
        parameters:
                   word_amount: amount of words whose frequencies you want to see; default is 2.
        return: a horizontal table showing the related words and their corresponding frequencies.

#### bar_chart(): a method for showing the bar chart with the word on the x-axis and their frequencies on the y-axis
        parameters:
                    amount_of_bars: the amount of bars to show in the bar chart; default value is 10 and maximum is 20. It's advisable to keep it below 
                                    15 for pleasing visual results.
                    bar_color: the color of the bars you want. It should be a string of either html color value names, or a valid color hex code.
                    background_color: change the background color of the bar chart, the default value is lightgray.
                    xlabel_name: the name of the xlabel, must be a string. The default value is Word.
                    ylabel_name: the name of the ylabel, must be a string. The default value is Frequency
                    title: the title of the bar graph, to add a title, pass a string as an argument.
                    x_ticks_rotation: the angle you want the xticks to be in, default is 90 degrees.
                    grid_color: the grid color you want, it must be a string.
                    grid_alpha: how much transparency do you want, default is 0.1. it must be a floating point value. e.g. 0.1, 0.2 etc. if unsure, leave 
                                as it is.
        return: a bar chart of the most frequent words in the document.

## StatsTweet
The class containing methods for getting the different textual statistics from a corpus or .txt document.

### Methods

#### show_special_characters(): method to show the special characters in the document
        return: a list of special characters in the text/document.

#### count_special_characters(): method that returns the count of special characters in the .txt document.
        return: the amount of special characters in the text

#### count_of_empty_strings(): method to return the amount of empty strings
        return: a list of empty strings

#### figure_of_speech(): method for splitting the text into the different parts of speech
        parameters: 
                   figure_of_speech: the specific type of figure of speech e.g. Nouns, Pronouns etc.
                   amount: the amount of words whose pos tags you want to see
        return: a dictionary of words and frequencies for the keys and values respectively

#### amount_of_nouns(): total amount of singular nouns in the text. for plural nouns, change the plural parameter to True.
        parameters: 
                   amount: the amount of adjectives you want to view, you can only pass an integer
                   plural: do you want to use singular or plural nouns? the default is singular and it expects a boolean argument.
        return: prints out the total number of nouns in the text along with their frequencies; if plural is true does same but for plural nouns.


## PredictionTweet

## SyntheticTweet

## SaveTweet

