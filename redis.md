## redis data structure
toplevel keys:
- for every asin we make a key
- 'updated_asins' we track the latest changes, those we have to process.

## asin-key like 'B01J670I36'
Sorted sets in the format: (timestamp, unparsed message)
Example how to iterate over every single message:
```python3
result = []
for asin in r.scan_iter():
    if asin != 'updated_asins':
        for message in r.zscan_iter(asin):
            result.append(len(message[0]))
    else:
        for newasin in r.sscan_iter('updated_asins'):
            print(newasin)
```

## key 'updated_asins'
A Set where the values are Asins.