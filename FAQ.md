### Q: What tech does this use?
LUCI is built on a custom fine tuned GPT3 model, trained on over 10 million QA pairs.

### Q: How does this differ from chatGPT/Regular GPT3?  
LUCI QA is built using a fine tuned model from the GPT3.5 series, and thus the underlying architecture is the same as ChatGPT. It is trained on over 10M question-answer pairs, and focuses on accurate question answering rather than creative generation. Therefore, there are a few key differences:
 * LUCI is designed for single-turn question answering, rather than conversational usage. It is focused on being a easy and useful alternative to search engines for finding precise answers to factual questions.
 * We argue that problems with using chatgpt-like models instead of search are that they tend to “make up” information quite often. This stems from the confusing training data it is fed, which is a mix of facts and fiction. Instead, LUCI is trained solely on factual, question-answer data, so that it can focus on providing accurate answers to user queries.

### Q: Will you offer multi-turn conversation capabilities in the future?
We intend to introduce multi-turn conversational abilities as a paid service in the future. This version (LUCI AI assistant) will also have additional features not found in chatgpt, such as:
* Ability to remember all your conversation history, not just the last 4000 words.
* Ability to reference and read outside material of arbitrary length- to be a more informed and useful personal assistant by training on information that is relevant to your profession/interests.  


### Q: Can LUCI write code?

Yes, LUCI is capable of writing basic code in a variety of languages. However, the output is currently limited to a 1000 token context size - and further, luci has not specifically be trained (yet) as a programming assistant, so the answers to tougher questions may not be accurate. Feel free to give it a shot!

### Q: How up-to-date is this model? 
This model contains all the intrinsic knowledge contained in the GPT3.5/Chatgpt series of models - which are up to date till approximately December, 2021. Plans of training it on more recent data are underway.

### Q: What is “knowledge mining”
The key challenge in building an oracle AI is creating a comprehensive database of question-answer pairs for the AI to learn from. Previous attempts have relied on manual curation or scraping of existing databases, which are time-consuming and prone to errors. To address this issue, we propose a novel approach called “knowledge mining”, which incentivizes users to ask unique and useful questions by rewarding them with Luci credits. More information can be found on the Token Economics page as well as in the question quality guide.

### Q: Will you ever store or sell personal data?
A: We never store or sell personally identifiable data (PII). We do store anonymised question-answer pairs to further train our model. In case you opt to participate in knowledge mining, we will also store your polygon address, to be able to issue periodic rewards to you.

More questions? Post on our subreddit [https://www.reddit.com/r/askluci/comments/zx9ff5/raskluci_lounge/?utm_source=share&utm_medium=web2x&context=3] , discord [https://discord.gg/mC4KVYfa] , or contact us directly at dorax [@] askluci.tech