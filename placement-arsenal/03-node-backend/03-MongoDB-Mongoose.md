# 🍃 MongoDB & Mongoose — Data Layer

---

## 1. MongoDB Basics

```javascript
// Connect
const mongoose = require("mongoose");
mongoose.connect(process.env.MONGO_URI)
    .then(() => console.log("MongoDB connected"))
    .catch(err => console.error("MongoDB error:", err));
```

## 2. Schema & Model

```javascript
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, "Name is required"],
        trim: true,
        minlength: [2, "Name must be at least 2 chars"],
        maxlength: [50, "Name max 50 chars"],
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        match: [/^\S+@\S+\.\S+$/, "Invalid email"],
    },
    password: {
        type: String,
        required: true,
        minlength: 8,
        select: false, // Don't include in queries by default
    },
    role: {
        type: String,
        enum: ["user", "admin"],
        default: "user",
    },
    age: { type: Number, min: 0, max: 150 },
    tags: [String],
    address: {
        street: String,
        city: String,
        state: String,
    },
    posts: [{ type: mongoose.Schema.Types.ObjectId, ref: "Post" }],
}, {
    timestamps: true, // createdAt, updatedAt
});

// Indexes
userSchema.index({ email: 1 });
userSchema.index({ name: "text" }); // text search

// Virtual (computed field, not in DB)
userSchema.virtual("profileUrl").get(function() {
    return `/users/${this._id}`;
});

// Pre-save hook (hash password)
userSchema.pre("save", async function(next) {
    if (!this.isModified("password")) return next();
    this.password = await bcrypt.hash(this.password, 12);
    next();
});

// Instance method
userSchema.methods.comparePassword = async function(candidate) {
    return bcrypt.compare(candidate, this.password);
};

// Static method
userSchema.statics.findByEmail = function(email) {
    return this.findOne({ email });
};

const User = mongoose.model("User", userSchema);
```

---

## 3. CRUD Operations

```javascript
// CREATE
const user = await User.create({ name: "Kartik", email: "k@k.com", password: "12345678" });
// or
const user = new User({ ... });
await user.save();

// READ
const users = await User.find();                           // all
const users = await User.find({ role: "admin" });          // filter
const user = await User.findById(id);                      // by ID
const user = await User.findOne({ email: "k@k.com" });    // first match
const count = await User.countDocuments({ role: "user" }); // count

// Chaining
const users = await User.find({ age: { $gte: 18 } })
    .select("name email age")       // fields to include
    .sort("-createdAt")              // sort (- = descending)
    .skip(10)                        // pagination
    .limit(10)
    .lean();                         // plain JS objects (faster)

// UPDATE
const user = await User.findByIdAndUpdate(id, 
    { name: "New Name" },
    { new: true, runValidators: true }
);
await User.updateMany({ role: "user" }, { $set: { active: true } });

// DELETE
await User.findByIdAndDelete(id);
await User.deleteMany({ active: false });
```

---

## 4. Query Operators

```javascript
// Comparison
{ age: { $gt: 18 } }       // greater than
{ age: { $gte: 18 } }      // greater or equal
{ age: { $lt: 65 } }       // less than
{ age: { $lte: 65 } }      // less or equal
{ age: { $ne: 25 } }       // not equal
{ age: { $in: [20, 25] } } // in array

// Logical
{ $and: [{ age: { $gte: 18 } }, { role: "user" }] }
{ $or: [{ role: "admin" }, { role: "moderator" }] }

// String
{ name: { $regex: "kar", $options: "i" } } // case-insensitive search

// Array
{ tags: { $in: ["javascript", "react"] } } // has any of these
{ tags: { $all: ["javascript", "react"] } } // has ALL of these
{ tags: { $size: 3 } }                      // array length = 3

// Exists
{ avatar: { $exists: true } }
```

---

## 5. Population (Joins)

```javascript
// Schema
const postSchema = new mongoose.Schema({
    title: String,
    content: String,
    author: { type: mongoose.Schema.Types.ObjectId, ref: "User" },
    comments: [{ type: mongoose.Schema.Types.ObjectId, ref: "Comment" }],
});

// Populate
const post = await Post.findById(id)
    .populate("author", "name email")       // populate author, select name+email
    .populate({
        path: "comments",
        select: "text createdAt",
        populate: { path: "user", select: "name" } // nested populate
    });
```

---

## 6. Aggregation Pipeline

```javascript
// Example: Get post count per user, sorted by count
const result = await Post.aggregate([
    { $match: { status: "published" } },         // filter
    { $group: {                                    // group
        _id: "$author",
        postCount: { $sum: 1 },
        avgLikes: { $avg: "$likes" },
    }},
    { $sort: { postCount: -1 } },                 // sort
    { $limit: 10 },                                // limit
    { $lookup: {                                   // join
        from: "users",
        localField: "_id",
        foreignField: "_id",
        as: "authorInfo"
    }},
    { $unwind: "$authorInfo" },                    // flatten array
    { $project: {                                  // select fields
        name: "$authorInfo.name",
        postCount: 1,
        avgLikes: { $round: ["$avgLikes", 1] },
    }},
]);
```

### Common Aggregation Stages
| Stage | Purpose |
|-------|---------|
| `$match` | Filter documents |
| `$group` | Group + aggregate ($sum, $avg, $min, $max, $count) |
| `$sort` | Sort results |
| `$project` | Select/rename/compute fields |
| `$lookup` | Join with another collection |
| `$unwind` | Deconstruct array field |
| `$limit` / `$skip` | Pagination |
| `$addFields` | Add computed fields |

---

## 7. Indexing

```javascript
// Single field index
userSchema.index({ email: 1 });         // 1 = ascending, -1 = descending

// Compound index
userSchema.index({ name: 1, age: -1 });

// Unique index
userSchema.index({ email: 1 }, { unique: true });

// Text index (for search)
userSchema.index({ name: "text", bio: "text" });
// Usage: User.find({ $text: { $search: "kartik developer" } })
```

---

## 🔨 TYPE-IT Drill

### Drill: Write a complete User model with validation + pre-save hook
<details><summary>Answer</summary>

```javascript
const mongoose = require("mongoose");
const bcrypt = require("bcrypt");

const userSchema = new mongoose.Schema({
    name: { type: String, required: true, trim: true },
    email: { type: String, required: true, unique: true, lowercase: true },
    password: { type: String, required: true, minlength: 8, select: false },
    role: { type: String, enum: ["user", "admin"], default: "user" },
}, { timestamps: true });

userSchema.pre("save", async function(next) {
    if (!this.isModified("password")) return next();
    this.password = await bcrypt.hash(this.password, 12);
    next();
});

userSchema.methods.comparePassword = async function(candidate) {
    return bcrypt.compare(candidate, this.password);
};

module.exports = mongoose.model("User", userSchema);
```
</details>

---

#node #mongodb #mongoose #placement-arsenal
