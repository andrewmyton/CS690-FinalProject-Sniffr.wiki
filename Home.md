# Welcome to the CS690-FinalProject-Sniffr wiki!

## Scenario

------------------------------------------------------------------------------------------------------------------
A Day in the Life of Ben

Morning

Ben’s alarm goes off, and Fluffy, his energetic golden retriever, is already by the bed, wagging her tail. Ben groggily remembers she’s due for her flea medication this week. Or was it last week? He mentally notes to check the date later but gets distracted making breakfast.

As Fluffy happily devours her food, Ben realizes he’s running low on dog treats. “Add that to the shopping list,” he mumbles to himself, already feeling behind.

 

Late Morning

Ben stops by the vet on his way to work to pick up Fluffy’s heartworm medication. The receptionist asks, “When’s her last vaccination update?” Ben freezes. He remembers getting it done last year but can’t recall the exact month.

He nods vaguely and decides to check his vet records when he gets home.

 

Lunch

At lunch, Ben chats with a coworker who also has a dog. They mention how they keep track of their pet’s needs using an app. “It reminds me about vet visits and even tracks my dog’s walks,” they say. Ben smiles politely but thinks, “I don’t need anything fancy; I just want to keep track of the basics.”

 

Afternoon

Ben gets a text from his partner: “Did you give Fluffy her flea meds yet?” Ben stares at his phone, trying to remember. Did he do it last week? He can’t be sure. “I’ll check the box when I get home,” he replies, feeling slightly guilty.

 

Evening

Back home, Ben finds a small pile of Fluffy’s vet receipts and medication boxes. He quickly realizes there’s no rhyme or reason to his record-keeping. “When did I last order her food? When’s her next checkup?” he mutters, flipping through papers.
Fluffy barks for attention, and Ben sighs. He sets the papers aside, promising to figure out a better system—later.

------------------------------------------------------------------------------------------------------------------

## Business Requirement
The business requirement is to create a program so that a user can track a dog's essential needs, such as a list of medications and when to administer them, viewing vet/vaccination records, and keeping track of to-do's (ordering treats, toys, food).


### Use Cases
- UC1: Collect medication data
  - [FR1: Log medication name and date administered](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/1)
  - [FR2: Show when next medication is due](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/2)
  - [NFR1: Usability- the system should be easy to use and intuitive](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/3) 


- UC2: Track vet visits
  - [FR3: Log vet visits](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/4)
  - [FR4: Log vaccinations given](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/5)
  - [NFR2: Scalability- The system should handle an increasing number of entries as the pet care needs grow over time (e.g. more records).](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/6)


- UC3: Collect reminders
  - [FR5: Track reminders/to-do's for pet](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/7) 
  - [NFR3: Performance- The system should respond quickly to the user's actions](https://github.com/andrewmyton/CS690-FinalProject-Sniffr/issues/8)


------------------------------------------------------------------------------------------------------------------


## Constraints

- Use dotnet version 8 and produce a console project as the user interface.
