# Prices, upgrades and expiry

## Buying a storage

A player types `/createstorage` and confirms. They pay the **Creation price**
and the storage appears where they stand, with the **Starting capacity**.

- Use whole dollars for the creation price.
- `0` makes storages free.
- **Storages per character** caps how many one character can own.

## Upgrades

Owners and managers can buy more space from the storage menu. Each upgrade adds
**Slots per upgrade**, and each one costs more than the last:

```
price = first upgrade price x (1 + increase) ^ upgrades already bought
```

The price is rounded down to whole dollars. The window stays open after a
purchase, so a player can buy several in a row.

**Example** with the shipped values (first upgrade $1.50, increase 0.1,
100 slots, start 5000):

| Capacity before | Upgrades so far | Price |
|---|---|---|
| 5000 | 0 | $1 |
| 5100 | 1 | $1 |
| 6000 | 10 | $3 |
| 7000 | 20 | $10 |

> The number of upgrades is worked out from the capacity. If you change
> **Starting capacity** or **Slots per upgrade** later, existing storages'
> next upgrade price changes too. A storage smaller than the starting capacity
> pays the first upgrade price.

## Bringing older storages up to a new starting capacity

**Starting capacity** only counts for new storages. To raise the ones players
already have, run this in your database, then `restart poggy_character_storage`:

```sql
UPDATE `character_storage` SET `capacity` = 5000 WHERE `capacity` < 5000;
```

Use your own starting capacity in both places. Bigger storages are left alone,
and nothing inside a storage changes.

## Expiry

With **Delete unused storages** on, player storages nobody has opened for
**Unused for** days are deleted when the script starts. There is no warning.
Job storages are never deleted.

Turn it off if your players store things for long breaks.
