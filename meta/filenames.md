# Filenames

## `/technical-ideas`

Files are prefixed like this:

- Literal `1`
- last two digits of year
- number of the month, 1-indexed, in hex
- number of day, zero-padded to 2 digits
- Literal `_`, OR: literal `-` followe by number
```

When the prefix ends with a `-` followed by another
number, the number is zero-padded arbitrarily, but will
be zero-padded consistently with other files under the
same prefix. This is so I have flexibility in how many
articles I can write per day using this convention.