# Getting started

Here is a quick guide to get you up and running with L2K. In order to make this tutorial cover all the features, we are going to walk through an example of setting up L2K for use with Xsplit.

## Step 1: Run the app

Before you run the application make sure that your Novation Launchpad is connected to your computer. After you are sure it is connected, execute the L2K.exe file.

You will be presented with the following window

![L2K Main Window](https://lh6.googleusercontent.com/cdbxgCBlk42gEfT-4N8EHK2hXu_erXOi1Qq6ugJdMHTB8cV0H6yCCAG4L8so_EWBnMoNQM1Cc_DQIAc=w1896-h859)

## Step 2: Map the key

Now that you have the app running, it's time to start mapping keys. There are a few different buttons of keys on your Launchpad and also a few different key binding types that L2K offers.

Buttons on the Launchpad are split into 3 categories:
- Toolbar buttons are the buttons on the top of your Launchpad (Up, Down, Left, Right, Session, User1, User2, Mixer). These are currently bindable as "normal" keys.
- Sidebar buttons are the buttons on the side of your Launchapad (Volume, Pan, SoundA, SoundB, Stop, TrackOn, Solo, Arm). These are bindable as "normal" and as "toggle" keys.
- Grid buttons are the buttons in the 8x8 grid on your Launchpad. They are bindable as "normal" and as "toggle" keys and can also be put in "groups".

L2K key binding types are split into 3 categories:
- "Normal" key binding is a simple press button fire keypress event. These buttons light up for half a second to indicate action and just pass the message to the OS.
- "Toggle" key binding is very similar to the "Normal" one except on how it works visually. So it still fires off a bound keypress event to the OS, but the button visually toggles. This is useful for when the same keyboard binding performs a toggle action in your software so you can visually see the status of the toggle on your Launchpad.
- "Group" key binding is really only specially built for my uses in Xsplit but other users might also find it useful. Again, just like "Toggle" it's only visual but it's a grouped toggle, in the sense that when a number of buttons are grouped, only one can be toggled at any given time (like radio buttons in forms). Note: Even though there is an option to make a binding toggleable and grouped, there is really no point in doing this, and it hasn't been properly tested).

Now that we introduced different types of buttons and bindings, we can get to work. In the window displayed (and shown above), select a button matching the location of the button on your Launchpad that you want to bind, and you will be shown a window similar to the following one.

![L2K Binding Window](https://lh4.googleusercontent.com/_EfYE6u_9xaeHyxx4Ncv7Cwv8tcpPMkxJKJakPTcPdhudZK_gQrunHtmoeevdZ0H51Eyt-4kPrNMMFM=w1896-h859-rw)

Click on to the keystroke mapping text input, press the desired keys on your keyboard, select the toggle and grouping options you desire and press OK.

The main window will update, the newly mapped button will be painted orange (both on the UI and the Launchpad hardware).

And there you go, you now have a Launchpad button mapped to a keyboard press action.

If you wish to remove a binding, select the Launchpad button, click in the keystroke mapping text input and press backspace. This will remove the mapping from the button instantly.

Finally if you wish to completely delete all your mappings, L2K keeps it's settings file in your documents folder under the UrsaLabs/L2K/ folder structure in the launchpadkb.ulf file.
