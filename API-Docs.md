The api URL is `https://www.answery.herokuapp.com/api/api.php`. all responses are in JSON.

<br>

**`?action=random`**

returns a random question out of all the questions in answery's list

**`?action=randomdynamic`**

returns a random dynamic question from answery's list (such as: which cat is cuter?)

**`?action=randomstatic`**

returns a random static question from answery's list (such as: How much do you like sunny days?)

~~**`?action=all`**~~

~~returns all the questions in answery's list.~~ (coming soon)






## Anatomy of a Response


### Question

```{
"question":"Leaves are swell right?",
"answerType":"multiplechoice",
"choices":[
    {...},
    {...},
    {...}
]
}
```

`question` - This is the text of the question and is included in every response to a valid api call.

`answerType` - This is a string specifying how the user should answer. Possibilities as of this writing are "short answer", "multiplechoice", and "rating".

`choices` - An array containing possible choices, if applicable. This will be included for multiple choice questions. If the array contains one value, that means that al the answers are programmatically the same (see next section), and as such, you may duplicate that value as many times as you wish to get you to your desired number of options for the user.


### Choices/Options


