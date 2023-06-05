## Ticket types

### Story

Ticket defining **what we want to be implemented** from someone's point of view, like Customer, Architect, Frontend/Backend engineer.

### Task

Ticket linked to the Story which is defining **what we need to do** in order to meet goals defined in the Story. Each Story might have more than one Task attached if it requires work which doesn't fit into one Task *ticket.

### Bug

Ticket linked to the already finished Story defining **what exactly doesn't work** as expected from point of view of the related Story.

### Fix

Ticket linked to the Bug defining **what exactly we need to fix**. Each Bug might have more than one Fix attached if it requires work which doesn't fit into one Fix ticket.

### Quickfix

Ticket linked to the Task defining **a fix for some issue introduced by some Task** which doesn't observable from the point of view of the related Story, or if Story is still in progress. Each Task can have more than one Quickfix attached if it requires more than one quickfix.

***

Stories and Bugs should be created in general Bingin repository. Tasks, Fixes and Quickfixes should be created in the according backend or frontend repository.

***

## Ticket relationships

_For the diagrams below **A --> B** means that **"description of ticket A has a link to ticket B"**_

### Relationships with parents

The following diagram defines the ticket relationships with its parents:

![image](https://github.com/fenya123/bingin/assets/35929293/5ad05af9-84be-4fe1-a0fd-b1ebb9191190)

It means that, for example, if you've created a Fix ticket, then its description should have a link to the corresponding Bug ticket.

Or if you've created a Task ticket, then its description should have a link to the corresponding Story ticket.

### Relationships with children

The following diagram defines the ticket relationships to its children:

![image](https://github.com/fenya123/bingin/assets/35929293/f3dbf3ab-328d-42ee-be1c-187ac21f9653)

It means that, for example, if you've created a Bug ticket, then you need to add a link to this Bug in the corresponding Story ticket description.

Or if you've created a Fix ticket, then you need to add a link to this Fix in the corresponding Bug ticket description.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/7).