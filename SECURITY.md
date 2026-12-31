# Security

## Report a weakness

Report it in private with [this form](https://github.com/osrs-clansocket/clansocket/security/advisories/new). Only you and the maintainers can read the report. A ticket on the [Discord server](https://discord.gg/RQ9H9naf7E) is a private thread and works as well. Please open no public issue for it.

State which part is affected, how to repeat it and what an attacker gains. Leave out the data of other players.

## What counts

- events that reach a service nobody approved
- a signed key that works after its end, or for another clan or player
- a way to act for a clan without being its Owner or Deputy Owner
- a request that stops the live service for everyone
- code of this repository that harms the computer it runs on

A test that floods the live service harms its users. Run the relay on your own computer for it. The README of [clansocket.relay](https://github.com/osrs-clansocket/clansocket.relay) shows how.

## Versions

A fix is made for the newest version alone.

The [privacy statement](https://clansocket.com/#privacy) says which data passes the relay and what is stored.
