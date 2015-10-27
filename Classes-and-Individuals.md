# Types and Individuals

OntoUML is built upon the fundamental distinction between Types and Individuals. And that is because we like classify things. 

**Types** are abstract _things_ we create to help us perceive and classify the world around us. These _things_ work as bundles of characteristics we can expect to encounter in other particular _things_ - the **individuals**.

Let's consider the type Person. Which characteristics does every Person have? We could say a head, a heart, arms, hands, legs, feet, eyes... Every person also has a weight, a height, an age. Maybe a name, place of birth, birthdate. 

Now let's consider you and me.  I am individual. And so are you. If you are reading this, I am confident to say that we are both people. We both have a heart, we both have a particular height and weight. We _exemplify_ what it is to be a Person. The relation that holds between us and the type Person is called **instantiation**.

Now, let's see some other examples of types and individuals them:

* **Person**: Bill Gates, Linus Torvalds, Barack Obama, Steve Jobs, Alan Turing, Messi
* **Football Player**: Neymar, Messi, Cristiano Ronaldo, Pelé, Maradona
* **City**: Rio de Janeiro, Milano, Barcelona, New York City, London, Lisbon
* **Operating System**: Windows, OS X, Ubuntu 
* **Company**: Apple, Samsung, Microsoft, Facebook, Nokia

If you pay close attention, you will see that we included Messi's name as an instance of Person and Football player. And that is fine! In fact, it very common that an individual instantiate many types at the same time. Me, for example, besides being a Person, I'm a Software Developer, a Brazilian, an Adult and a Man.

Whenever we refer to the term **extension of a type**, we mean every individual that instantiates that type in a particular instant of time. As an example, let's assume that the type Web Browser. Last year, we could say that its extension contained 5 individuals: Chrome, Internet Explorer, Safari, Firefox, Opera. This year, however, after Microsoft Edge's release, the extension of Browser grew by 1.

When we build a model in OntoUML we are formalizing the characteristics that a group of types have.