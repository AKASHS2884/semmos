# Engineering Assignments

**Date:** 2026-11-21

**@Team** - I did not have the time to write full tickets this weekend. Instead, I've outlined assignements. As a team, we will get start using tickets in the coming weeks but, for now, because of the demands on my time, we will necessarily need to operate a bit less formally. As you work through your assignments, if creating, tracking, and closing tickets helps get your work done, feel free to do so. Do not, however, create tickets for the sake of writing tickets. No one is being measured on ticket velocity, so there is no need to create tickets for the sake of metrics collection.

## Uday - Apps perspective / App development

- **Own the entire app dev experience**. Think about how a non-technical user would want to develop applications, including the features for chat, file editing, version history, preview, publishing, etc.
- Considerations:
  - **File system refreshes** - Files on the server can change without pushing updates to the front end. So we need an ability to refresh. There are refresh buttons/icons on most pages. It *may* make sense to put refresh in the title bar to the left of the overflow menu.
  - **File syncing** - When developing with a subscription model, the source code is edited on localhost and pushed to the server.
  - **File editors** - Inside the Apps perspecive, there are two editors tabs (Files and Code) that do two different things. They should likely be combined so there is only one place to edit files. *Probably* this means having a Files tab (because that is what all the other resource perspectives have). *Probably* this means incorporting the unigue Code functionality into the Files functionality. Consider a starting prompt like "Explore the Apps perspective’s Code and Files tabs. First inspect their implementations and briefly explain their purposes, capabilities, and overlap. Then help me decide whether to keep them separate, rename them, or combine them. Ground the discussion in concrete user tasks; don’t implement changes yet." Finally, consider user roles and ensure that the SMSS remains is available to owners.
  - **Important Note 1**: The file editor implementation is shared throughout the application (almost all perspectives have a Files tab, there is a editor in the User Settings, etc.), so changes to the File editor needs to be considered in the context of a shared component, not just the Apps perspective and the App development use case.
  - **Important Note 2**: There are a number of file editor related tickets in GitLab about the file editing experience. As you think through the implementation, please read the existing tickets.
- **Drawer** - The Apps perspective has a Drawer that holds two tabs (although only one seems to show by default?). Consider what information should/should not be shown in the Drawer and when that information should be present.
- **Terminal** - The Apps perspective has a terminal. Explore it's purpose and limitations. Understand how it should be used.
- **Configuration tab** - Right now the Configuration tab only has one configruation option (the app icon), which *might* be a bit strange. Determine what, if anything we should do about this. Options might be
  - Leave it as is (this is where I'm leaning, but I'd like a second opinion)
  - Move the resources into Configuration
  - Move the icon config someone else and remove the Configuration tab (note: this would have some implications on creating a new app, as right now creating a new app take the user to the Configuration tab)
  - **Note**: The Configuration tab is a low priority, as it works fine and it is UX. In light of all the other itesm, Don't prioritize or spend too much time on this.
- **Chat experience** - Explore how the chat experience (e.g., attached files, selecting agents, etc) works. Look at how SEMOSS does it. Consider what the experience should be.

## Jon - General UI clean up

### Your misson
Implement consistency across the UI. Fix things that are objectively wrong. Be sure to coordinate with others as appropriate (e.g., Mahir maybe working in Cowork and Uday is working the Apps perspective)
- **Important note**: This is not an overhaul or a major UX refactoring. The goal is to work within the existing design decisions and make them incrementally better and more consistent. My feeling is this is an effort with dozens of small changes (effort ranging from 1 to 8 hours each), rather than a small handful of sweeping changes.

### Known issues (listed in rought order of importance)
- **Agents → Configuration**: The panel does not use cards. It probably should. Consider and implement a better/more consistent experience. This is probably one of the larger efforts.
- **Guardrails → Overview** The panel provides a markdown description out of the box. No other perspective's resources do this. It is unclear to me that this description is useful. The description in Overview also *appears* to be duplicated. Go to the integration sidebar then navigation to SDK & Pixel → Overivew to see the same description in a different panel. This task might take understanding what the backend serves to understand what the right approach is.

- **Access Control**
  - Mahir added Model Usage Limits to Access control. I haven't looked into this but my intuition is this should not be on the Access Control tab and *might* be better in it's own tab or on the Configuration tab. The help associated with this (How Use Limits Work) also need to be looked at.
  - Effective Permissions. Mahir added this to Access Control well. This UX is not good. Since you have a deep love of SEMOSS's permission model, it is probably good to first understand the permissions behavior (you can be our first expert and educate the rest of us) then it will likely make sense to update the UI.
  - I think I set this panel to regular width and it should probably be wide width
- **Command pallet**. We have one. I'm not sure we want one. Personally, I like command pallets, but I don't think the users we are catering to want/need one. If that is true, it's just code that can make our codebase larger and contain bugs. It also feels like a feature that is a good addition to a stable product with a stable UI/UX (which Bastion is not). I'm leaning toward removing it. What do you think?
  - Note: the pallet does have (at least) one use right now: it is used for search in Cowork. Whatever we do with the pallet, we still need a way to search Cowork rooms.
- The **hover for the room list in Cowork** is a little strange. Specifically, hovering the overflow menu should probably change the background for the entire row
- **Add filtering to the catalog screen**.
- **Overview page** (on nearly all perspectives)
  - The behavior associated with resizing the screen horizontally is wonky when changing the horizontal space while the tools sidebar is visible
  - Mahir added "Your Usage Limits", which doesn't feel like it is in the right spot. *Perhaps* this should be a tool for the sidebar.
- We have a (potentially global) **focus issue** (I often see it with buttons) that comes up in a number of different scenarios. Here is one way to recreate:
  - Open any resource tab (e.g., Model → Overview)
  - Hide the navigation sidebar by clicking the show/hide button in the title bar
  - Cmd+tab to any other window on your OS
  - Cmd+tab back to our app
  - The show/hide button tooltip shows (which it should not)
- **Model → Configuration**
  - Genenarlly speaking, I like the one long page with cards layout. There are some problems though: capability selection, web search, and image generation all seem suboptimal
- The **hove background color on the notification screen** is the same as the color of the delete botton
- **Model → Guardrails** are a mess. I would put this low (perhaps last) on the priority list. There is other work that needs to be done with Guardrails that may impact a UI udpate. 

## Integration - Ganesh / Ragesh
- **@Ragesh** - Identify three buckets of integrations: now, soon, and later. Put every integrations, including oAuth providers (Administration → Configuration), databases, vector db, models, functions, and storage in a bucket.
- **@Ragesh** **@Ganesh** - start to burn down the now bucket

## Shaik / Mahir - Work with Ken on his mission app
Intro and kick-off on Tuesday.


## Rithvic - Create a mission app
- Use a database and a ML model accessed via an MCP that exposes a functions
- Identify the points of friction

## TBD - CI/CD and initial security scanning
TBD.

## TBD -  MCP Perspective
TBD.