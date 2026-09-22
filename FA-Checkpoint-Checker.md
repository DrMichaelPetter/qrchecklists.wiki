The FA Checkpoint Checker helps tracking people along a sequence of checkpoints with several checkers in parallel.

## Install

QR checklist App is best executed in (mobile) **Chrome** or **Firefox**. Make sure to call it via one of these two browsers to make sure, that you get decent access to your device's camera. Also, You might want to use this webpage like a native app - you can achieve this via _Add to Home screen_. The particular wording of this option might vary from Linux to MacOS, iOS to Android, Firefox to Chrome:

![install](https://github.com/user-attachments/assets/1ab2c093-8765-48e8-a76b-b4048ed29e02)


## General Concept for Checkpoints:

A checkpoint is a named collection of persons. A checkpoint usually refers to a given domain of viable persons, which is fixed at creation time of a checkpoint. 

### 1. Creating a new Checkpoint:
In the most basic form, you give a _New Checkpoint_ a name -- say "Tageswanderung 2024" --  for referral to this checkpoint later on. This creates a checkpoint with the name "Tageswanderung 2024" locally on your machine from scratch and fixes its domain to all known persons without any filter.

### 2. Using the Checkpoint:
Now, you may remove/add persons to the checkpoint by 
- manually selecting <img height="24" alt="plus" src="https://github.com/user-attachments/assets/8fa0d34b-6449-4f96-9282-11a0ea6a7fdf" />
 or <img height="24" alt="minus" src="https://github.com/user-attachments/assets/ed7a418a-50c2-4f92-a64f-d0df89306a8d" /> on a person
- simply scan their QR-code with the QR button
- mass remove/add persons from a hotel by clicking on the respective K?? name
- clear the list by pressing _clear list_ <img height="32" alt="clear" src="https://github.com/user-attachments/assets/33e471b5-5167-4206-a682-5348813bd7aa" />


Your changes are stored locally on your device persistently, until you decide to delete the checkpoint.

**Side Note**: _Participants which are not originally in the domain of this checklist can still be registered via QR code. They appear highlighted in the checklist though, to flag their special status_

### 3. Follow-up Checkpoints:
Starting from an existing checkpoint, you may create a _Follow-up Checkpoint_ via 
<img height="32" alt="clone" src="https://github.com/user-attachments/assets/ba9e89ac-5180-4025-854a-baa36a6deee4" />
 , which has a domain, that is **restricted to a subset** of all known people. The subset consists in all checked persons from the checkpoint, from which you derived your Follow-up Checkpoint.

**Example:** _You started with Checkpoint A at the bus-stop, and checked 34 people from hotel AA into checkpoint A. Now, you create Follow-Up Checkpoint B, based on Checkpoint A. Checkpoint B starts empty, but with exactly those 34 people from checkpoint A as its domain._

**Side-note:** Once, a checkpoint has been created as a Follow-Up _F_, it is decoupled from its parent checklist. This means, _F_'s domain is fixed at the moment of creation, and remains constant even if the underlying checkpoint changes its checklist.

## Sharing Checkpoints via Cloud

### Sharing in General
- You can publish a checkpoint via _share_ <img height="32" alt="share" src="https://github.com/user-attachments/assets/f0faee03-b1a9-4d28-9ed7-80f7fe811abc" /> under a handle (hashtag+name) as a copy of the current checkpoint, duplicating its currently checked entries and its domain. _The original checklist lives on separately and may be deleted without consequences to the shared checkpoint_
- In the subscription management, you can retrieve a URL for sharing specific subscriptions with other users
- Other contributors can subscribe to the same list via the _Subscriptions_ menu or via _Manage Checkpoint Subscriptions_ on the home page
- Contributors can locally modify their instance of the checkpoint - these modifications are at first not visible to other contributors
- Contributors can choose to publish their changes by pressing synchronize <img height="32" alt="synch" src="https://github.com/user-attachments/assets/b1bbb93a-2ab9-4d9b-a53f-f9bfc19d7a44" /> to push their changes to the cloud
- Other contributors can receive these changes by actively pressing synchronize <img height="32" alt="synch" src="https://github.com/user-attachments/assets/b1bbb93a-2ab9-4d9b-a53f-f9bfc19d7a44" />

**Important note:** _on synchronization, the cloud instance and the local instance will join their set of checked people. Internally in the cloud joining checkpoints is a set-union operation. Once, a person has been checked locally, and synchronized with the cloud, it **will remain checked** for this tagged checkpoint. People that have been locally removed after synchronization from the checklist may become re-checked again upon the next synchronization the cloud_

### Best Practices:

- You can still remove participants from a checkpoint if you have not synch'ed the checkpoint with the cloud. Best to only synch once you are shure that the change is ready to commit, _e.g. when a bus leaves, attendees are unlikely to drop from the checkpoint list - it is safe to synch then_
- Removing people from a list does not work for subscriptions - however, if your event has separate phases of increasing and decreasing participants, you can create a _Follow-Up List_ as soon as the increasing phase is done and publish this for phase 2, _e.g. after the busses have dropped of people at the target location, you create a follow-up list and publish this for retrieving participants in phase 2_