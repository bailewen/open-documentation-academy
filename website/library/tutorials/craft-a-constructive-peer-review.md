# Craft a constructive peer review
This tutorial covers how to conduct a peer review of documentation. Learning how to conduct peer review can be used to improve your feedback on any topic.

## Why are peer reviews important?
A peer review is about making sure the content is the strongest version of itself, for now, while also making contributors feel valued and supported. Peer reviews are an effective way to collaborate with other writers and stakeholders, and they strengthen your own writing over time.
## Prerequisites
You will need to understand:
-	**Your audience:** You should be able to get the document's purpose and intended audience from the author, issue, or pull request. 
-	**Style requirements:** You should have access to the style guide or contribution guidelines the document should follow.
-	**The subject:** You will need basic familiarity with the subject, or access to someone who can answer technical questions.

If the document includes steps you can verify, you will also need a way to do so, preferably a test environment. 
## Steps
1.	Identify the audience
2.	Read as an end user
3.	Read as a reviewer
4.	Read as an information architect
5.	Get specific
6.	Summarize

### Identify the audience
Good documentation starts with the reader. Always imagine yourself as a person who would actually be reading this document as that will frame your review. Is the content aimed at the casual desktop user just trying to set up their Wi-Fi, or is the intended audience a network admin setting up WireGuard (a VPN) between a home server and a laptop?
### Read as an end user
For the first readthrough, note where you get confused or find yourself backing up and rereading passages. Those little mental hiccups are signs that the writing could be improved. But also note the areas you like and take notes on those as well. Note your expectations and notice if information is provided when you expect it or need it or if you find yourself stuck on an idea you wish had already been explained. 
You only get one first impression. Take notes but don't get too bogged down in the details on your initial readthrough. On your first readthrough.
### Read as a reviewer
Your second pass is when you check for accuracy, verify subject matter, and look for gaps. This is when you stress test the information provided. If it is a how-to, this is when you test the steps against a real environment. If there are references, you may want to check them. In this step, real domain knowledge can be a powerful tool.

Ask yourself:
-	Does this make sense?
-	Are important details wrong or missing?
-	Is the information complete?
-	What assumptions are being made about the user and the resources?
Take notes. Record any issues as you find them.

### Read as an information architect
This is when you look for structural issues. 
-	Is information chunked well?
-	Do headings match the content that follows?
-	If there is an outline near the beginning, does the document deliver as promised?

This is the stage where you may find issues with the structure of the document. You may want to recommend information be rearranged in some way, or you may identify entire sections you feel the document lacks. Check for illogical transitions between sentences and paragraphs, but also get a bird's eye view of the content to see how it holds up as a whole. Look for opportunities to simplify, reorganize, or possibly expand.

### Get specific
Make a concise list of things you liked and things you didn't. You can include positive items like:
-	Clarity
-	Readability
-	Information chunking

And of course identify areas to improve. Look for:"
-	Confusing passages
-	Missing information
-	Items you wished were linked
-	Concepts needing clarification
-	Basic style or formatting issues

Then support your ideas with concrete examples and explain how to implement your feedback.
Specificity is golden. Telling an author, "I found this passage confusing" is not as helpful as, "Your opening passage introduced three points but the content that followed only addressed two of them." If there are formatting issues, let them know exactly where they are. Provide guidance and explain the reasons why you are proposing changes. It helps contributors learn, and they will be able to spot mistakes or improvements by themselves in the future.


**_Note_**: Be mindful of the number of concrete examples you provide. Sometimes one or two key examples are enough to set the contributors up for success without overwhelming them.

### Summarize
A summary is the last thing you write, but should be your opening. Open with a short summary of your impressions, what you liked, any themes or repeating issues you noticed. Keep the tone positive and always keep the end user in mind. Never forget your audience.  

When you put what you’ve learned so far into practice, a constructive peer review may look something like this: 

>_“Thank you for your contribution, I like how you [**positive feedback**]. The section on [**section name**] was nice but I think it might be even better if [**recommendation**]. Everything was [**positive feedback**], but I saw some places where I think we could improve the [**area for improvement**]. For example, I noticed [**recurring pattern**] in several places. I think it might work better if we [**recommendation**] instead. Additionally, **our users** would benefit from having [**concept**] explained because [**reasons**]. Here is how I would apply it: [**concrete example**]._
>
>_Lastly, you can take a look at our **style guide**, which I forgot to link in the initial issue (sorry for that!). ”_



## Next steps
If you are interested in learning more about how to format, label, and decorate your feedback, we encourage you to read about [Conventional Comments](https://conventionalcomments.org/).


<!---
### Content Review

* **Overall structure and flow**:
  * Are the steps presented in a logical sequence that guides the user effectively?
  * Is the language simple for the user to understand?
  * Have all the terms been clearly defined?
* **Accuracy and completeness**:
  * Does the document present any information that could be unclear or misleading to the user?
  * Are all steps accurate and free from mistakes?
  * Do the steps' code snippets work when followed?

### Clarity and readability

* **Formatting and consistency**:
  * Are headings and subheadings used consistently?
  * Are lists and tables used effectively?
  * Are images and diagrams used to support the text?

### Mechanics and Style

* **Spelling and grammar**:
  * Are there any spelling or grammar errors?
  * Are punctuation and capitalization consistent?
* **Style and tone**:
  * Is the tone consistent throughout the document?
  * Are there any areas where the tone could be improved?

### Additional Checks

* **Links and references**:
  * Are all links working correctly?
  * Are references properly cited?
* **Examples**:
  * Do the real-world examples effectively enhance the understanding of the documentation's topic?
  * Do the real-world examples resonate with the user?
-->
