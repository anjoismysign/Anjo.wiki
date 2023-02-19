###### The background

I remember back in the day in class, we were told that there were two ways of gathering input from users without needing to use a Scanner object. It was either using JOptionPane or doing our own form with Java Swing. The issue with JOptionPane is that as far as I remember, you were only able to gather one variable at a time, then you had to go through the next JOptionPane window. Imagine, I remember making a library using recursion so it kept asking if the user still wanted to keep inputting data 🤡. The issue with doing our own form is that it needs us to spend time with it, it's not like JOptionPane where you write a single line and you got your form. That's why I had the purpose of AnjoPane. The idea behind it is to keep the best of both. While writing a very complex form (gathering any amount of variables/data inside the same form) you would spend seconds writing it, and it's dynamic which means that it doesn't require you to customize where each component should be, etc.

###### Instructions

I will first explain how to initialize it.

```
AnjoPane form = AnjoPane.build("VERIFIER", OptionType.OK_CANCEL, AnjoTextField.build("Full name"),
                               AnjoComboBox.build("Type",new String[]{"TEACHER", "STUDENT"}),
                               AnjoTextField.build("ID"));

/* 
*  Components need to be AnjoComponents!
*  "VERIFIER" will be the title of the form.
*  I used OK_CANCEL since I would like to
*  know if the user canceled before
*  retrieving data from the form.
*  QUICK NOTE: Remember components
*  insertion order since it will be
*  used whenever retrieving their input.
*/
```

In this previous example, I made use fo OK_CANCEL, which has CANCEL button.
I should check if user canceled and then gather the input!

```
AnjoPane form = AnjoPane.build("VERIFIER", OptionType.OK_CANCEL, AnjoTextField.build("Full name"),
                               AnjoComboBox.build("Type",new String[]{"TEACHER", "STUDENT"}),
                               AnjoTextField.build("ID"));

boolean continue = form.saidYes(); //Not only checks for 'YES' but for 'OK' as well.
if (!continue)
    return;
//As I said earlier, we need to remember the insertion order of components. Index starts at 0.
String fullName = form.getTextField(0);
String type = form.getComboBoxText(1);
String id = form.getTextField(2);

//object initialization logic
```

You can also add an image after the OptionType and before the components parameter.
The image will be used as icon. If not provided, no icon will be used.
Need to say that it still looks neat without icon 🦾