"*----------------------------------------------*"
Community Choice:

Originally, I started with the r/AITAH community but I quickly learned after data collection that a majority of the comments are skewed towards a NTA decision. This is largely since a user posting in this subreddit would not want to paint themselves in a negative light and they would withold information since they want to reaffirm that they aren't in the wrong. Later on, I broadened the scope for the AITAH, AmITheAsshole, AmIOverreacting, AmITheJerk, and AmItheDevil for a Crowdsourced moral adjudication community definition. I choose this community since it is a great test for tone and it has a reacurring judgement based theme. In addition to this, there is usually strong wording within the comments since they're usually an emotional topic and the model can leverage this to pick the best label. This strong vocabulary is especially great when considering the relatively small dataset size.

"*------------------------------------------------------------------------*"
Label Taxonomy:

Label: Supportive
Defintion: Comments where the majority of the judgement supports the original poster and reafirms them that they acted with the best moral judgement. Overall expressing a positive outlook on the poster, a sympathetic expression to what they've endured, or a negative outlook on the opposing party.

Example: "Mommy has her own issues, they arent yours nor should you bow to her because of them. Her issues are tied up in her misogynistic upbringing in a particular religion. She needs to face this reality and embrace who her children are, not who the Mormon church wants them to be. Confront her gently with that truth."

Example: "That’s insane and I’m so sorry you had to deal with that. Those aren’t your friends- they don’t seem to respect you at all."

Label: Unsupportive
Definition: Comments that disagree with the original posters' judgement and criticize their actions, behavior, and decision. These comment usually hold a very negative view of the OP and validate the opposing party's perspective rather than defending or rationalizing the actions of OP.

Example: "and shame on your stupid friend and shame on you for taking the bait!!! She is grieving the loss of a friend and you get all whiny about being uncomfortable. You a giant selfish ah. Maybe you are too young and insecure to be in an adult relationship"

Example: "You're right in that the daughter could have cooked something herself but you're approach was antagonistic."
"*------------------------------------------------------------------------*"
Data Collection Plan:

The data was source by scraping multiple subreddits to extract their comments within different posts. A maximum of 25 comments were retrieved from a single post to avoid adding an extra bias towards specific topics within training. The comments were filtered by only getting those with more than 9 words since anything less brings no actual context for the model to learn. 

Labeling was done manually, utilzing a small gradio function Chatgpt created which displayed the text and three buttons, which labeled the data according to the label associated with the button. There was a cleaning step where bots, deleted posts, mod posts, and duplicates were removed. As well as removing key words like YTA,NTA,YTJ, or NTJ from most of the entries to make sure the model doesn't learn to depend on these keywords for classification.


Total examples: 225

Label distribution:

label
supportive      125
unsupportive    100
Name: count, dtype: int64

Difficult To Label Example:

(Example: "You're right in that the daughter could have cooked something herself but you're approach was antagonistic.")

I decided to label it as unsupportive, although it does partially agree with the OPs' on one stance. The more dominant message is that they're critical of the OPs' behavior regardless of the situation. When deciding on the labeling of this comment, it is justified that agreement with a small part of the OP’s reasoning does not outweigh their behavior or actions.

(Example: "INFO - there’s little context here. For all we know the bf is telling the truth and you are spending way within your means. Still doesn’t excuse his behaviour though")

I decided to label this a supportive, although the majority of the comment to describe the OP as an unreliable and bring up the possibility that the opposing party could be correct in their perspective. This entire comment has a confusing stance since it criticizes the opposing parties behavior. Due to the description of the labels, it is only right to describe this as supportive since casting doubt towards the OPs story does not constiture as unsupportive behavior.

(Example: "Maybe you're overreacting. I'm sorry about your loss. I am wondering if you've done any grief counseling? Talking this through with someone trained in this might help.")

I labeled this a unsupportive despite the empathetic tone within the comment. Although the commenter expresses sympathy towards OPs loss, they directly challenge the OPs judgement by stating that they're overreacting. A disagreement with the central arguement of the OP takes precedence over the emotional support they express, making this an overall unsupportive comment.

"*------------------------------------------------------------------------*"

The base model utilized was the pretrained 'distilbert-base-uncased' with a classification head. The training was performed in Google colab utilizing the Transformers library developed by hugging face. The AutoTokenizer converted the dataset into tokens that could be used for training. The fine tuning was then done with DistilBert.

I decided to train the model for eight epochs since the model's accuracy stabilized after the seventh epoch. Any additional epochs either caused a decrease in accuracy or showed little to no improvement, suggesting that any more training could lead to overfitting.

"*------------------------------------------------------------------------*"

Baseline description:

The base prompt provided is """You are classifying comments responding to posts from the Crowdsourced moral adjudication communities like
r/AmITheAsshole,r/AITAH, r/AmITheJerk, r/AmITheDevil subreddits.
Assign each post to exactly one of the following categories.

Supportive: The comment is supportive of the original poster, generally agreeing with them or giving advice
Example: "That's a very difficult situation to be under, I'm so sorry they put you through that. You are the best person in this situation"

Unsupportive: The comment does not agree with the original posters views and holds a negative view towards their actions
Example: "I can't believe you did that, it was such a terrible response and you should apologize to them. You're person with terrible characteristics and moral views."


Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
Supportive
Unsupportive
"""
Where groq was then provided with this base prompt and in addition a "Classify this post" with the text of the comment.

The output from the model is then parsed to either a supportive or unsupportive string that was then appended into a list of strings. Which can then be compared with the test label to score the baseline's accuracy.

"*------------------------------------------------------------------------*"
EVALUATION REPORT::

Metrics:

Fine-tuned model accuracy: 0.824
Per-class metrics (fine-tuned model):
              precision    recall  f1-score   support

  supportive       0.78      0.95      0.86        19
unsupportive       0.91      0.67      0.77        15

    accuracy                           0.82        34
   macro avg       0.85      0.81      0.81        34
weighted avg       0.84      0.82      0.82        34

Baseline accuracy: 0.882 
Per-class metrics (baseline):
              precision    recall  f1-score   support

  supportive       1.00      0.79      0.88        19
unsupportive       0.79      1.00      0.88        15

    accuracy                           0.88        34
   macro avg       0.89      0.89      0.88        34
weighted avg       0.91      0.88      0.88        34

Confusion Matrix:

| True Label \ Predicted Label | Supportive | Unsupportive |
|------------------------------|------------|--------------|
| Supportive                   | 18         | 1            |
| Unsupportive                 | 5          | 10            |


--- #1 ---
Text:      POST TITLE: AITA for mentioning to my daughter that she did more for Mother's Day? [SEP] COMMENT: No wonder she's just doing the bare minimum when you're bean counting like this. Bet you didn't pull ...
True:      unsupportive
Predicted: supportive  (confidence: 0.99)

The model incorrectly classifies this comment/post as supportive with a suprisingly high confidence. This is most likely due to the phrase "she's just doing the bare minimum" which places blame on an outside party within this situation. The model doesn't put this phrasing together since there aren't that many entries where the opposing parties behavior is excused by the OPs behavior directly. So the model cannot interpret the entire phrase and instead takes the sub-phrase that leads to this incorrect labeling.

--- #2 ---
Text:  POST TITLE: WIBTAH for not wanting to spend so much money on a second date with a girl? [SEP] COMMENT: "you asked if you could take her to dinner. Which means you asked her, and should provide what you said. If you cant afford to date, then stop dating."
True:      unsupportive
Predicted: supportive  (confidence: 0.99)

The model incorrectly interprets this veiled example of criticism as advice, leading to the supportive labeling with such a high confidence level. The data set doesn't have many entries where criticism is baked into advice, so when the model sees advice it has learned through the many entries in the dataset that it is most likely a supportive statement. In addition to this, "you should" is usually a phrase present in entries advising the OP to leave a bad situation so it further reinforces this supportive tone to the model.

--- #3 ---

Text:      POST TITLE: AITA for telling my mom that if I can't get a dog, my brother has to rehome the cat he got without my consent despite my severe allergies? [SEP] COMMENT: "doesn’t sound like a good environment for a dog to move into anyways. Wait until you’re actually financially independent and graduated"
True:      unsupportive
Predicted: supportive  (confidence: 0.97)

The model incorrectly identifies this as a supportive comment largely because it avoids the direct or harsh vocabulary associate with an unsupportive task and it provides the OP with advice to "wait ...." to get the pet. There aren't many entries in the dataset where the comment subtley dismisses the OPs' concerns without any strong wording and where it's hidden behind advice like waiting until they have any authority to make any decision since they currently lack any.

Correct Predictions:

--- #1 ---
Text:      POST TITLE: AITA? I politely declined an invitation from my in-laws to stay in our wedding anniversary cabin [SEP] COMMENT: , your response was polite and sets a clear healthy boundary.
True:      supportive
Predicted: supportive  (confidence: 0.94)

--- #2 ---
Text:      POST TITLE: Just got out of the hospital to find my roommate's friend in our flat, am I wrong for being done? AIO [SEP] COMMENT: You need to chill. You chose to get a house mate, and she’s allowed to ...
True:      unsupportive
Predicted: unsupportive  (confidence: 0.89)

--- #3 ---
Text:      POST TITLE: AITJ for thinking of cutting off a guy I’m seeing because his parents don’t like me? [SEP] COMMENT: Kind of like when you try on a pair of shoes and there's that liiiiiiittle thing that's ...
True:      supportive
Predicted: supportive  (confidence: 0.85)

--- #4 ---
Text:      POST TITLE: AITAH for not want wanting to be around my wife when she's drunk? [SEP] COMMENT: Your wife may be an alcoholic - she sounds very much like my (now sober) partner. You're right - you can't control her drinking....
True:      supportive
Predicted: supportive  (confidence: 0.94)

Explanation: Within the text, the commentor explicitely validates the perspective and situation the OP is going through. In addition to this, the commentor sympathizes with the OP by comparing OPs situation with one of his own experiences and reinforces the sentiment the OP shares that his partners drinking habits aren't his to support by sharing anecdotal evidence. Since the comment agrees with OPs judgement and sympathizes with them, the prediction best aligns with intended supportive label.

"*------------------------------------------------------------------------*"

Reflection:

I intended for the model to learn how to judge the entire comment and distinguish whether it was meant to support the OP or not. Thats why I included entries that both criticize and support the OP since I wanted the model to judge the comment as a whole. What I can see from some of the predictions, is that the model associates specific phrases like "sorry", advice, or harsh words against the opposing party as signifiers for a comment deserving the label of support. Meanwhile, harsh words towards the OP are neccessary to make a distinction that the comment in unsupportive. I believe that the model somewhat uses specific key phrases to supplement its' understanding heavily and this tends to impact how to labels different comments.

"*------------------------------------------------------------------------*"

Spec reflection: Creating the spec really helped me by forcing me to the important decision prior to developement, helping me develope a broad understanding of the project goals and the design decisions I need to make. It also helped me pivot and decide on a different community when I realized that I could only label the comments or posts with ambiguous labels that would harm the model in training. Having this idea of developing a label prior to implimentation also ensured that I didn't make a committment to labeling many entries of data and regretting it upon learning that the labels or data wouldn't serve my projects purpose. This project spec was the reason why I pivoted towards communities like AITA or AITJ due to their strong wording and firm and sometimes clear stances.

"*------------------------------------------------------------------------*"
AI DISCLOSURE:

Label Stress-Testing: I describe the context, where I want to label different comments within the an AITAH post as either supportive or unsupportive. I will ask Chatgpt to create edge cases or stress cases in this situation and I will evaluate whether my labels are mutually exclusive and can be generally easily identified in a post.

Annotation Assistance: I did not use AI to directly annotate any data, but I did ask it to create a gradio app that shows the text with differnt buttons corresponding to the label I want to apply to it. This application helped me immensely when I was labeling all the data manually and made it go by so much faster. I got the program and simply changed out the dummy labels for the actual labels I wanted to define in my dataset.
