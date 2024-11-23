# What are Chronomaps?

Chronomaps are timeline and map based interfaces for documentary or fictional media fragments.
The currently supported media types are:
* images
* audio clips
* news screenshots
* youtube videos
* mockups of microblogging posts (tweets)
* mockups of Instagram posts
* mockups of Wikipedia pages

Each fragment is mapped geographically and temporally and appears both on the timeline on and the map. Each fragment serves as a situated peeping hole to a past or a future, both history and fiction based.

Chronomaps are based on a 2021 Speculative Tourism project by Mushon Zer-Aviv and Shalev Moran titled Sea Change. That project was developed by Adam Kariv with additional design work by Guy Saggee. The latest iteration was developed to support new Speculative Tourism projects and the Rashomon of Used Futures project developed in the 2023-2024 Futures Design class at Shenkar taught by Mushon Zer-Aviv

At this point Chronomaps is invite only. For any questions email us at mushon at shual.com

# Step by Step Instructions

## 1. Activate your Account

- You will receive an email from noreply@chronomaps.net with an invite to Baserow (check your spam)
- Accept the invitation
- Complete your details

## 2. Create a new chronomap
- Click the `Create new` button
  - Choose `From Template`
  - Under the `Speculative Tourism` option choose `Chronomap Template`
  - Click the `Use this template` button
- It would appear as the last `New Chronomap` at the bottom of the sidebar
  - Click the menu next to the name Rename  as `YOUR NAME's Chronomap` (For example: `Shalev Moran's Chronomap`)
- Fill [this short form](https://manage.chronomaps.net/form/NTQ80L3-K9eOxXKMOCHmAxmnIcFMeEqTSuqPhtz1KY8)
  - Your database ID can be found in the sidebar menu in brackets (For example `Shalev Moran's Chronomap (17)`)
- As soon as your timeline is published, it will appear on the main [Rashomon of Used Futures page](https://www.chronomaps.net/44/)

## 3. Basic setup of your chronomap
- Open the `Authors` table in your database
  - Change `Your Name` to your real name as it would appear online
- Open the `Settings` table in your database and edit these fields first:
  - `Title` - title for the sidebar & directory page
  - `Subtitle` - subtitle for the sidebar & directory page
  - `Infobar_Content` - the info bar appears automatically for new visitors and is the first thing people see about your chronomap when they open it.
  - `Thumbnail` - this is the image that will appear in the main list
  - `New_Entry_Form` - this is really critical to allow contribution from the Chronomap interface. Follow these steps:
    - Open the `Content` table
    - Switch the view from `Grid` to `New Entry`
    - Click the `Share Form` button
    - Copy the link
    - Go back to the `Settings` tab
    - Paste the link as a new value for the `New_Entry_Form` field
  - Other settings are optional and are described in the table itself

## 4. Add a new fragment to the chronomap
  - Open your chronomap (you can probably [find it here](https://www.chronomaps.net/44/))
  - Click the `+` button
  - Follow the instructions from there

## 5. Edit and publish existing fragments
  - Open your database on the `Content` tab
  - Make sure you're in the `Grid` view (and not the `New Entry` view)
  - Identify your latest fragment
  - Feel free to edit any of the fields as you see fit
  - Switch the `Status` of the fragment from `Pending` to `Published`
  - Congratulations, your fragment is now live on your chronomap
  - Repeat steps 4+5 to add more fragments

## 6. Approve or reject fragment contributions
  - Any visitor can contribute to your chronomap
  - Their contributions will not appear before you approve them like you approved your own
  - You can find the new contributions in the `Content` tab
  - If you choose to publish a contribution copy the name and email of the contributor and add them to the `Authors` tab as `Contributor`
  - In the `Content` tab switch the `Authors` from `I'm a new author` to the contributor's name
  - Switch the `Status` of the fragment from `Pending` to `Published`
  - Done.