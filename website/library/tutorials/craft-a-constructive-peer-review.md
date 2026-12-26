# Crafting a constructive peer review
In this tutorial, we will walk through the peer review process, with some sample documentation included to practice on. We want to work together to make sure the content is the strongest version of itself possible, while also making contributors feel valued and supported. 

Peer review is an effective way to collaborate with other writers and stakeholders, an important tool for quality control, and an excellent opportunity to learn and improve together. 

By the time you have completed this tutorial, you will have:
-	learned how to conduct a peer review.
-	learned how to provide friendly constructive feedback.
-	completed your first (practice) peer review.


## Prerequisites
We will need to understand:
-	**Our audience:** We should be able to get the document's purpose and intended audience from the author, issue, or pull request. 
-	**Style requirements:** We will need access to the style guide or contribution guidelines the document should follow.
-	**The subject:** We will need basic familiarity with the subject, or access to someone who can answer technical questions.

If the document includes steps we can verify, we will also need a way to do so, preferably a test environment. 
## Steps
1.	Identify the audience
2.	Read as an end user
3.	Read as a reviewer
4.	Read as an information architect
5.	Get specific
6.	Summarize

### Identify the audience
Good documentation starts with the reader. We always imagine ourselves as a person who would actually be reading this document as that will frame our review. Is the content aimed at the casual desktop user just trying to set up their Wi-Fi, or is the intended audience a network admin setting up WireGuard (a VPN) between a home server and a laptop?
### Read as an end user
For the first readthrough, we note where we get confused or find ourself backing up and rereading passages. Those little mental hiccups are signs that the writing could be improved. But lets also note the areas we like and take notes on those as well. We note our expectations and notice if information is provided when we expect it or need it or if we find ourself stuck on an idea you wish had already been explained. 
We only get one first impression. Take notes but don't get too bogged down in the details on our initial readthrough. 
### Read as a reviewer
Our second pass is when we check for accuracy, verify subject matter, and look for gaps. This is when we stress test the information provided. If it is a how-to, this is when we test the steps against a real environment. If there are references, we may want to check them. In this step, real domain knowledge can be a powerful tool.

Let's ask:
-	Does this make sense?
-	Are important details wrong or missing?
-	Is the information complete?
-	What assumptions are being made about the user and the resources?
Take notes. Record any issues as you find them.

### Read as an information architect
This is when we look for structural issues. 
-	Is information chunked well?
-	Do headings match the content that follows?
-	If there is an outline near the beginning, does the document deliver as promised?

This is the stage where we may find issues with the structure of the document. We may want to recommend information be rearranged in some way, or we may identify entire sections we feel the document lacks. Check for illogical transitions between sentences and paragraphs, but also get a bird's eye view of the content to see how it holds up as a whole. Look for opportunities to simplify, reorganize, or possibly expand.

### Get specific
Now it's time to make a concise list of things we liked and things we didn't. It's good to include positive items like:
-	Clarity
-	Readability
-	Information chunking

And of course identify areas to improve. Look for:"
-	Confusing passages
-	Missing information
-	Items we wished were linked
-	Concepts needing clarification
-	Basic style or formatting issues

It's important to support our ideas with concrete examples and explain how to implement our feedback. Specificity is golden. Telling an author, "I found this passage confusing" is not as helpful as, "The opening passage introduced three points but the content that followed only addressed two of them." If there are formatting issues, point out exactly where in the document they are. We provide guidance and explain the reasons for proposed changes. It helps contributors learn and spot similar mistakes or opportunities for improvement by themselves in the future.



**_Note_**: Be mindful of the number of concrete examples you provide. Sometimes one or two key examples are enough to set the contributors up for success without overwhelming them.

### Summarize
A summary is the last thing we write, but it should be our opening. We open with a short summary of our impressions, what we liked, any themes or repeating issues we noticed. Keep the tone positive and focused on the document not the author.

So let's put it all together. A constructive peer review may look something like this: 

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
