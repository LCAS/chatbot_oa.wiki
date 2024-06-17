
**Introduction**

Social robots can provide multi-modal human-computer interactions, i.e.,
robots can respond in various ways to different types of input. For
example, a human could ask a robot for directions and the robot could
respond by speaking to them or by navigating to the requested location.
In this activity, you will have the chance to learn how such
interactions can be designed and developed. You will implement a simple
behaviour to enable a simulated robot to react to what a human says.

**What do you need?**

You will need to use a Linux based operating system (e.g. Ubuntu). On
our lab PCs, when you start-up the PC, you will be asked if you want to
use Windows or Ubuntu – **make sure you click Ubuntu**.

  - The username and passwords are both “computing”

If you are NOT using our lab PCs, then you will also require the
following software:

1.  Docker: <https://docs.docker.com/get-docker/>

2.  Git: <https://git-scm.com/book/en/v2/Getting-Started-Installing-Git>

After installing this software, you can download the code we have
created to get you started:

1.  Open a terminal (a terminal is a text-based interface for your PC)

2.  Copy and paste the following command into the terminal:

> git clone https://github.com/LCAS/chatbot\_oa

1.  > If the chatbot\_outreach\_activity folder already exists, run the
    > following command before running git clone:

> rm -rf chatbot\_oa

3.  Navigate into the folder you just downloaded:

> cd chatbot\_oa

We have provided you with a chatbot that has limited conversational
capabilities. During this activity, you will improve it.

# Part 1 – Running the existing chatbot

  - To start the existing chatbot, go back to the terminal window and
    run the following command (copy-paste followed by Enter):

> ./talk.sh

  - It will take a few seconds to load the chatbot model. It is ready to
    start a conversation when you see the following:

> Bot loaded. Type a message and press enter (use '/stop' to exit):
> 
> Your input -\>

  - Now, if you type a message (e.g., “Hi there\!”), you will receive an
    answer from the bot:

> Bot loaded. Type a message and press enter (use '/stop' to exit):
> 
> Your input -\> **Hi there**
> 
> Hey\! How are you?
> 
> Your input -\>

Keep talking with the bot, exploring what are its capabilities and where
does it fall short in understanding the meaning of your text. As you
will quickly realise, this bot is quite limited in terms of text
understanding and ability to respond. **It is your job to make it
better\!**

# Part 2 – Exploring and extending the Chatbot

In this part, we are going to explore how the bot “understands” the
meaning of the user’s prompts and how it “decides” what to reply.

1.  Open the Visual Studio Code app on your computer

2.  Click on ‘File’ -\> ‘Open Folder’ and locate the folder named
    chatbot\_oa. Select the folder and click ‘Open’.

3.  The left side bar should now contain a list of the files within the
    opened folder. Double click on the data/nlu.yml file to open it.
    (NLU stands for Natural-language understanding.)

You can see that the file is organised in a list of **intents**, with
each having a name and a bunch of examples. For example, we can see that
the intent named ‘greet’ is defined as follows:

> \- **intent**: greet
> 
> **examples**: |
> 
> \- hey
> 
> \- hello
> 
> \- hi
> 
> \- hello there
> 
> \- good evening
> 
> \- hey there
> 
> \- let's go
> 
> \- hey dude
> 
> \- goodevening
> 
> \- good afternoon

This portion of the file tells the bot that every time the user writes
something from the example list their intention is to *greet* to bot.
This is why they are called intents; the bot tries to understand what
the user is talking about by categorising the text into one of the
intents specified. Note that because the bot uses **Machine Learning**
to recognise intents it can generalise to texts that are not present in
the training data (the examples list) but looks similar enough.

  - Verify that the chatbot can generalise to different texts that are
    not present in the training data but refer to the same intent. For
    example, try saying “good morn\!” or “hey girl” and notice how the
    bot can classify it as a greeting.

<!-- end list -->

  - Now, create a new intent of your choice\! For example, give the bot
    the ability to talk about movies by adding the following at the end
    of the file data/nlu.yml (this is just an example, be creative and
    add your own new intent 😊):

> \- **intent**: favourite\_movie
> 
> **examples**: |
> 
> \- what is your favourite movie?
> 
> \- do you like any films
> 
> \- can you suggest me a movie to watch?
> 
> \- which movie do you enjoy the most?

The more examples you provide, the more the bot will be able to learn
and generalise to variations of the same intent.

  - Save the file once you have finished defining your new intent (press
    Ctrl+s).

You have now defined a new intent; however, this is not automatically
detected yet if you try eliciting it when talking to your bot. We need
to modify another 2 files. The first is the *domain* file, where we
specify which intents we want our bot to recognise and what responses it
should give. The second one is the *rules* file which matches each
detected intent to the corresponding response uttered by the bot.

  - Open the file domain.yml and add the newly added intent name to the
    intents list. This tells the bot that the intent should be detected
    when reading the user’s input. For example:

> **intents**:
> 
> \- greet
> 
> \- goodbye
> 
> \- affirm
> 
> \- deny
> 
> \- mood\_great
> 
> \- mood\_unhappy
> 
> \- bot\_challenge
> 
> \- goodmorning
> 
> \- favourite\_movie \<-- we’ve appended this one

  - To the responses section of the domain file, add a response that the
    bot should give to user when the intent is detected. You can give
    any name to the response; choose one that make sense based on the
    intent, such as:

> utter\_fav\_movie:
> 
> \- text: “My favourite movie is WALL-E”

  - Save the file.

  - Open the file data/rules.yml and add a rule that makes the robot
    reply every time the user performs the intent. For example:

> \- rule: Say favourite movie anytime the user asks
> 
> steps:
> 
> \- intent: favourite\_movie
> 
> \- action: utter\_fav\_movie

  - Save the file.

Now, everything is ready to test your improved chatbot\!

  - Stop the current bot by typing /stop in the chat and pressing Enter.

  - Type ./train.sh and press Enter. This will re-train the chatbot with
    the new training data that contains your new intent.

  - Once training is finished, launch again the chatbot with the
    ./talk.sh and talk to the new bot\!

# Part 3 – Creating conversational stories

Let’s try to constrain the conversation flow between the user and the
bot by specifying *stories*. Stories are defined as a sequence of steps
which need to be fulfilled during the conversation. The steps can be
intents, fulfilled when the user writes something that activates an
intent, and actions, specifying the bot actions in response of the
intent's activations. In this way, an intent or action can only be
detected or executed if they happen in the context of a defined story.
Let’s try to embed our new intent inside a story.

  - Let’s define a new response in the domain.yml file:

> utter\_movie\_sad:
> 
> \- text: “I like to watch movies when I am sad...”

  - Save the file.

  - Now open the file data/stories.yml. You can see that there are a few
    stories already defined. Take a look at them.

  - Go to the story named “sad path 2” and modify it adding your intent,
    such as:

> \- story: sad path 2
> 
> steps:
> 
> \- intent: greet
> 
> \- action: utter\_greet
> 
> \- intent: mood\_unhappy
> 
> \- action: utter\_cheer\_up
> 
> \- action: utter\_did\_that\_help
> 
> \- intent: deny
> 
> \- action: utter\_movie\_sad \<-- add these 3 lines
> 
> \- intent: favourite\_movie \<-- and remove the
> 
> \- action: utter\_fav\_movie \<-- old last line

  - Save the file.

  - Remove the rule you have created in the previous section from the
    file data/rules.yml.

Every time the bot fails to cheer up the user, now it will try a second
time by suggesting them to watch a movie, and it will then be receptive
to detect the intent “favourite\_movie”.

Now, everything is ready to test your improved chatbot\!

  - Stop the current bot by typing /stop in the chat and pressing Enter.

  - Remain in the terminal, and type ./train.sh and press Enter. This
    will re-train the chatbot with the new training data that contains
    your new intent.

  - Once training is finished, launch again the chatbot with the
    ./talk.sh and talk to the new bot trying to follow the “sad path
    2”\!

  - Run ./visualise.sh to see a visual representation of the stories.

# Part 4 – Contextualising conversation

An additional way to improve our chatbot is by giving it the possibility
of extracting entities from text to have a more personalised
conversation. We are going to give the bot the ability to remember our
name and use it for custom replies.

  - Open the file nlu.yml and add a new intent called “name” that
    detects when the user is disclosing their name. For example:

> \- **intent**: name
> 
> **examples**: |
> 
> \- my name is \[Francesco\] (name)
> 
> \- I am \[Andrea\](name)
> 
> \- I’m \[Simon\](name)
> 
> \- \[John\](name) is my name
> 
> \- \[Michelle\](name)
> 
> \- I am called \[Jude\](name)
> 
> \- people call me \[Ali\](name)

In this way, you are adding a few examples of names to detect (between
square brackets) and you are saying that those words represent the
entity called name (between round brackets). The more examples you
provide of the entity, the better the model will be able to learn and
generalise to other names.

  - Add the intent “name” to intents list in the domain.yml file.

  - Define two new bot responses in the domain.yml file, the first for
    asking the user’s name and the second to greet the user by including
    their name in the utterance. This can be done in the following way:

> utter\_ask\_name:
> 
> \- text: “What is your name?”
> 
> utter\_greet\_name:
> 
> \- text: “Hey {name}, pleased to meet you\!”

  - Now we are ready to create a new story “introductions” that uses the
    intent and responses with arguments in stories.yml :

> \- story: introductions
> 
> steps:
> 
> \- intent: goodmorning
> 
> \- action: utter\_greet\_guess
> 
> \- intent: bot\_challenge
> 
> \- action: utter\_iamabot
> 
> \- action: utter\_ask\_name
> 
> \- intent: name
> 
> entities:
> 
> \- name
> 
> \- action: utter\_greet\_name

Now, everything is ready to test your improved chatbot\!

  - Stop the current bot by typing /stop in the chat and pressing Enter.

  - Remain in the terminal, and type ./train.sh and press Enter. This
    will re-train the chatbot with the new training data that contains
    your new intent.

  - Once training is finished, launch again the chatbot with the
    ./talk.sh and talk to the new bot trying to follow the
    “introductions” story\!

  - Run ./visualise.sh again and check how the story flow changed.

## **Unleash your creativity and write a new story of your choice\!**