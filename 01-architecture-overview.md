# Bittensor Architecture Overview

*Notes from Day 2 — Feb 6, 2026*

---

## Subnet
- Mini economy focused on one specific AI commodity
- Independent marketplaces where miners compete
- Types of commodities: text completion, image generation, storage, computing power, etc.
- Splits monolithic system into specialized competitions
- Supports 256 nodes: 64 validators and 192 miners

---

## Miners
- Do the actual computing
- Receive tasks from validators
- Goal: produce the highest quality results
- Registration is a non-refundable cost in TAO
- Low ranking miners can be kicked off subnet

---

## Validators
- Judges — evaluate miners' work
- Send tasks to miners and evaluate those tasks
- Penalties for being an outlier — better to remain consistent with other validators

---

## Axon-Dendrite Model
- **Axon**: started by miners (server)
- **Dendrite**: started by validators (client)
- **Synapses**: data objects sent back and forth

---

## Yuma Consensus
- Turns scores into payments
- Takes validators' scores, adjusts for stake, clips outliers, and calculates exactly how much TAO for validators and miners
- If a validator rates too high, they are penalized

---

## Bonds
- Validators build bonds to miners over time through an exponential moving average (EMA)
- More consistently you score miners in line with consensus → stronger bonds → more emissions

---

## Emission Split
- 41% miners
- 41% validators
- 18% subnet owner

---

## Blockchain (Subtensor)
- Stores: balances, transactions, registrations, weight submissions, and stake delegations

---

## TAO & Tempo
- Every 360 blocks (~72 minutes), emissions are calculated and distributed
- This is the "heartbeat" of the network

---

## Root Network (Subnet 0)
- Ranks other subnets
- Determines how much of the total network emissions each subnet receives
- Creates competition amongst subnets as well
