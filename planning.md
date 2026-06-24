
"*----------------------------------------------*"
Community Choice:

Originally, I started with the r/AITAH community but I quickly learned after data collection that a majority of the comments are skewed towards a NTA decision. This is largely since a user posting in this subreddit would not want to paint themselves in a negative light and they would withold information since they want to reaffirm that they aren't in the wrong. Later on, I broadened the scope for the AITAH, AmITheAsshole, AmIOverreacting, AmITheJerk, and AmItheDevil for a Crowdsourced moral adjudication community definition. I choose this community since it is a great test for tone and it has a reacurring judgement based theme. In addition to this, there is usually strong wording within the comments since they're usually an emotional topic and the model can leverage this to pick the best label.

"*----------------------------------------------*"
Label: Supportive
Defintion: Comments where the majority of the judgement supports the original poster and reafirms them that they acted with the best moral judgement. Overall expressing a positive outlook on the poster, a sympathetic expression to what they've endured, or a negative outlook on the opposing party.

Example: "Mommy has her own issues, they arent yours nor should you bow to her because of them. Her issues are tied up in her misogynistic upbringing in a particular religion. She needs to face this reality and embrace who her children are, not who the Mormon church wants them to be. Confront her gently with that truth."

Example: "That’s insane and I’m so sorry you had to deal with that. Those aren’t your friends- they don’t seem to respect you at all."

Label: Unsupportive
Definition: Comments that disagree with the original posters' judgement and criticize their actions, behavior, and decision. These comment usually hold a very negative view of the OP and validate the opposing party's perspective rather than defending or rationalizing the actions of OP.

Example: "and shame on your stupid friend and shame on you for taking the bait!!! She is grieving the loss of a friend and you get all whiny about being uncomfortable. You a giant selfish ah. Maybe you are too young and insecure to be in an adult relationship"

Example: "You're right in that the daughter could have cooked something herself but you're approach was antagonistic."
"*----------------------------------------------*"
Data Collection Plan

The data was source by scraping multiple subreddits to extract their comments within different posts. A maximum of 25 comments were retrieved from a single post to avoid adding an extra bias towards specific topics within training. The comments were filtered by only getting those with more than 9 words since anything less brings no actual context for the model to learn. Labeling was done manually, utilzing a small gradio function Chatgpt created which displayed the text and three button, which labeled the data according to the buttons label. There was a cleaning step where bots, deleted posts, mod posts, and duplicates were removed. There is an expected 250 examples, but 450 were produced and for training purposes it had to be balanced by reducing the quantity of entries with a specific label.

"*----------------------------------------------*"
Evaluation Plan:

We hope to see an accuracy of 0.65 with a macro F1 of 0.6, these numbers are good enough metrics.

Measuring the accuracy gives us a number that we can compare against different training variables and allow us to test to improve the model. The macro F1 variable is especially important since it penalizes imbalance bias which is intrinsically introduced into the model since the one label is more prominent in the data set. It stops the model from simply guessing the more dominant label as a way to improve accuracy.

"*----------------------------------------------*"
Hard edge cases:

A situation where a comment could be ambiguous between the two labels is one where there it "tough-love" towards the OP where they tell them to "grow up for their piece of mind". The general sentiment behind these types of posts are positive so they should be labeled as supportive, although, it could confuse the model and cause issues with accuracy. But the model has to learn these distinctions since it will encounter these types of posts often. There is also a possibility that a post will criticize all the parties involved in the situation within the post, whichever is criticized the most decides how this post is labeled.
"*----------------------------------------------*"

AI TOOL PLAN:

Label Stress-Testing: I describe the context, where I want to label different comments within the an AITAH post as either supportive or unsupportive. I will ask Chatgpt to create edge cases or stress cases in this situation and I will evaluate whether my labels are mutually exclusive and can be generally easily identified in a post.

Annotation Assistance: I do not plan on using AI to help me with annotation

Failure Analysis: Chatgpt indentified the pattern that the majority of the failures are entries that are labeled as "unsupportive" and some are not extremely negative towards the OP or try to instead support the opposing party slightly.