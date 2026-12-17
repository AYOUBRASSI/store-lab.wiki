## Run the baseline

```bash
gcc -Wall -Wextra store.c -o store.exe
./store.exe
```

At 10,000 visits and 2% conversion, the model predicts 200 orders.

| Basket | Expected sales |
| --- | --- |
| USD 45 | USD 9,000 |
| USD 50 | USD 10,000 |

## Change one input

```bash
sed 's/basket = 45/basket = 50/' store.c > ../variant.c
gcc -Wall -Wextra ../variant.c -o variant.exe
./variant.exe
```

Each order adds USD 5 to the baseline. Only visits and conversion determine the order count, so it stays at 200. [Check the same case in the portfolio](https://ayoubrassi.github.io/?basket=50#lab).
