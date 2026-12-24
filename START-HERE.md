# Start here: Task 2, VPC Network and Subnet Plan

This is all you need for your certificate. `README.md` describes the full project. It is optional, for those who want to do more.

## Steps

1. **Learn the numbers.** A network in the cloud is a block of addresses. A block /24 has 256 addresses, and the provider keeps 5, so 251 are free. How many are free in a /26 and in a /22?
2. **See what is needed.** Open capacity.csv. Use only the three rows with env = prod: public, app and data. Each one is needed in the three zones a, b and c. That makes nine small networks (subnets).
3. **Choose the sizes.** Take the number of hosts, add 30%, and choose the smallest block that is big enough. Write down your calculation.
4. **Find free space.** Look at existing-networks.csv. Choose one large private block that nobody uses, for example something in 10.x.
5. **Give out the addresses.** Give each of the nine subnets its own block. Check with a free subnet calculator or with Python (ipaddress) that no two overlap.
6. **Draw and explain.** Draw the network: three zones, nine subnets, the internet. Which subnets can be seen from the internet, and why not the data? Write 5 to 8 sentences.

## What you submit

- One public link to your table, the drawing and the explanation (Google Drive or GitHub)

Write this title at the top of your work: **Task 2: VPC Network and Subnet Plan**

Paste one link that opens without signing in into Task 2 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- Each subnet is big enough, with the calculation.
- No two blocks overlap, and none overlaps an existing network.
- The data subnets have no way to the internet.
