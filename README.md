# MongoDB Cheat Sheet

A personal reference I built while going through the MongoDB Complete Course. Covers everything from basic CRUD to aggregation pipelines. The cheat sheet is available as both an interactive HTML file (with copy buttons) and a PDF you can print or keep offline.

## What's inside

- **JSON vs BSON** — what actually gets stored on disk and why BSON exists
- **Databases & Collections** — show, use, create, drop
- **Insert** — insertOne, insertMany, ordered vs unordered, case sensitivity
- **Read** — find, findOne, projection
- **Comparison operators** — $eq, $ne, $gt, $gte, $lt, $lte, $in, $nin
- **Logical operators** — $and, $or, $not, $nor
- **Element & array operators** — $exists, $type, $size, $all, $elemMatch
- **Cursor methods** — count, limit, skip, sort
- **Update** — $set, $unset, $rename, $push, $pop, positional operator
- **Delete** — deleteOne, deleteMany
- **Indexes** — create, list, drop, unique, text index, explain()
- **Aggregation pipeline** — $match, $group, $sort, $project, $unwind, $limit, $skip, $addFields
- **Atlas, Compass, Node.js driver, Mongoose** — quick overview and install commands

## Files

| File | What it is |
|------|-----------|
| `index.html` | Interactive cheat sheet with copy buttons |
| `mongodb-cheatsheet.pdf` | Printable version, same design |

## Preview

The cheat sheet is styled after the Adnan Khan MongoDB course slides — dark navy background, yellow section headers, color-coded operator grids, and before/after diagrams for insert and delete operations.

## Usage

Clone the repo and open `index.html` in your browser, or download the PDF directly.

```bash
git clone https://github.com/Adnan1035/mongodb-cheatsheet.git
cd mongodb-cheatsheet
open index.html
```

## Resources

- [MongoDB Docs](https://www.mongodb.com/docs/)
- [mongosh Reference](https://www.mongodb.com/docs/mongodb-shell/)
- [Mongoose Docs](https://mongoosejs.com/docs/)


---

Made while learning. If something's wrong or missing, open an issue.