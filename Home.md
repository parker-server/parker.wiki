# Collections, Reading Lists & Story Arcs

Parker organizes comics using metadata from ComicInfo.xml files. Understanding the difference between Collections, Reading Lists, and Story Arcs helps you organize your library effectively.

## Collections

**Purpose:** Group similar themed but standalone books together

**ComicInfo.xml Field:**
```xml
<SeriesGroup>Name of Collection</SeriesGroup>
```

**Use Case:** 
- Thematic groupings of standalone issues
- Publisher initiatives that aren't traditional series
- One-shots with a common theme

**Examples:**
- DC Pulp Heroes (annuals with pulp-inspired heroes)
- Planet DC (various DC annuals with international themes)
- DC's 'One Year Later' issues across many titles after the events of Infinite Crisis
- Holiday specials across different series

---

## Reading Lists

**Purpose:** Publisher-defined events, omnibus editions

**ComicInfo.xml Fields:**
```xml
<AlternateSeries>Name of Reading List</AlternateSeries>
<AlternateNumber>1</AlternateNumber>
```

**Use Case:** 
- Official publisher multi book events (Legends, Infinite Crisis, War of the Gods, Inferno) designed to be read in a particular order
- Trade paperback reading orders
- Omnibus volumes
- Marvel Unlimited/DC Universe recommended orders

**Example:**
```xml
<AlternateSeries>Crisis on Infinite Earths</AlternateSeries>
<AlternateNumber>4</AlternateNumber>
```
```xml
<AlternateSeries>Infinity Gauntlet</AlternateSeries>
<AlternateNumber>1</AlternateNumber>
```


---

## Story Arcs

**Purpose:** Track narrative storylines that span multiple sequential issues within the same series

**ComicInfo.xml Field:**
```xml
<StoryArc>Name of Story Arc</StoryArc>
```

**Use Case:** Sequential issues that make up a story arc self contained within the same comic series

**Example:**
```xml
<StoryArc>The Many Deaths of the Batman</StoryArc>
```
(Spanned issues #333-335 of Batman volume 1)


---

## Quick Reference

| Feature | Primary Field | Multi-value? | Typical Use |
|---------|--------------|--------------|-------------|
| **Collection** | `<SeriesGroup>` | No | Themed groupings |
| **Reading List** | `<AlternateSeries>` | No | Publisher collections, events |
| **Story Arc** | `<StoryArc>` | No | In-series sequential issue story |

---

## Best Practices

1. **Collections** = "Thematically related standalone books"
2. **Reading Lists** = "How the publisher packaged and intended the order in which to read it"
3. **Story Arcs** = "The narrative thread across issues within the same book"

