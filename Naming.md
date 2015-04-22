# Naming
### Why?
* Improve the maintainability and comprehensibility
* Avoid utilisation errors
* Avoir bad interpretation
* Replace comments
* It's an investment

### Rename when?
* All the time...
* Change of behaviour
* If there is an error
* Ambiguous terms
* Someone does not understand

### Rules
* 1. Name that reveal what is **intended** => Why it exists?; what is the goal?; how it is used?
```
public List<Cell> getFlaggedCells() {
    List<Cell> flaggedCells = new ArrayList<Cell>();
        for (Cell cell : gameBoard)
            if (cell.isFlagged())
                flaggedCells.add(cell);
        return flaggedCells;
}
```
* 2. Prevent misinformation => use proper conventions
* 3. Make significative distinctions between concepts => don't use words that add superfluous noise to it. Names are easily distinguishable.
```
int caracterePreModification = ’a’;
int caracterePostModification = ’a’;
```
* 4. Pronounceable names => Easy mental representation, easier communication.
```
class Customer {
    private Date modificationTimestamp;
    private final String recordId = "102";
}
```
* 5. Searchable names => No magic numbers, use constants instead. No abbreviations, unless they are part of the business model. Use long enough names.
* 6. No cryptic prefixes => Uniformity