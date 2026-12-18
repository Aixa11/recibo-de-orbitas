# Architecture

Settlement on Cardano. The satellite carries the hash, not the money.

![Architecture](../assets/architecture.png)

## Integrators

Banks, processors, and wallets use one API: create stream, claim, freeze, daily statement. They do not run a node. KYC stays with them.

## Hot path

One UTxO per agreement. The validator is the clock.

Fields: sender, recipient, total amount, claimed amount, start, end, cliff, cancelable.  
State: open, or frozen by quorum.  
Unit for the bank: stable asset when ready. ADA pays fees only.

## Exception path

1. Ground-station quorum signs the message.  
2. Satellite store-and-forward carries hash, counter, and signature.  
3. Pass registry on the ground stores the same hash.

The satellite does not custody value and cannot redirect funds.

## Closing rule

See [closing-rules.md](./closing-rules.md).

## Scale

The satellite is the exception. The everyday path is terrestrial.
