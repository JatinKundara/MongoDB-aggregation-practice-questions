# MongoDB aggregation practice questions


77 practice questions, from basic to advanced, across three collections.

## Collections

- `users`: about 1000 documents with `name`, `age`, `gender`, `isActive`, `eyeColor`, `favoriteFruit`, `registered` (date), `company` (`title`, `email`, `phone`, `location.country`, `location.address`) and `tags` (array).
- `authors`: `_id`, `name`, `birth_year`.
- `books`: `_id`, `title`, `author_id`, `genre`.

## Level 1: Basic

Stages: `$match`, `$project`, `$sort`, `$limit`, `$count`.

- Q1. Find all users who are active (`isActive: true`). Show only `name`, `age`, `gender`.
- Q2. Count how many users are female, then how many are male, using `$match` + `$count` (one query each).
- Q3. List the 5 oldest users, sorted by age descending.
- Q4. Find users whose `favoriteFruit` is `"banana"` and `age` is greater than 30.
- Q5. Show `name` and `company.title` for all users, without `_id`.
- Q6. Find users whose company is located in `"USA"`.
- Q7. Count the total documents in the `users` collection using aggregation.
- Q8. Skip the first 10 users and return the next 10 (pagination), sorted by `name`.

## Level 2: Grouping

Stage: `$group` with `$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`.

- Q9. Count users per gender.
- Q10. Count users per `favoriteFruit`, sorted by count descending.
- Q11. Find the average age of all users.
- Q12. Find the average age per gender.
- Q13. Find the min, max and average age per `eyeColor`.
- Q14. Count users per country (`company.location.country`), top 5 only.
- Q15. Count active vs inactive users.
- Q16. Count users per company title, showing only companies with more than 1 user.
- Q17. For each country, get a list of all user names (`$push`).
- Q18. For each `favoriteFruit`, get the unique eye colors (`$addToSet`).

## Level 3: Date operations

Operators: `$year`, `$month`, `$dateToString`, plus `$min` / `$max` on dates.

- Q19. Count users registered per year (`$year` on `registered`).
- Q20. Count users registered per month (`$month`), sorted by month.
- Q21. Count users registered per `"YYYY-MM"` using `$dateToString`.
- Q22. Find the earliest and latest registration date.
- Q23. Find users registered between 2016 and 2018.
- Q24. Find the year in which the most users registered.
- Q25. Find the average age of users per registration year.

## Level 4: Arrays

Stages and operators: `$unwind`, `$size`, `$addToSet`, `$setUnion`.

- Q26. Add a field `tagCount` with the number of tags per user (`$size`).
- Q27. Find users having more than 4 tags.
- Q28. Find the most common tag across all users (`$unwind` + `$group`).
- Q29. Find the top 10 tags with their counts.
- Q30. Find users who have the tag `"ad"` (use `$match` on the array).
- Q31. Find users with duplicate tags in their array (e.g. `"consequat"` twice). Hint: compare `$size` of `tags` with the size of its `$setUnion`.
- Q32. For each tag, list the distinct countries where it appears.
- Q33. Find which tag is most popular among female users only.

## Level 5: Expressions and computed fields

Stages and operators: `$addFields`, `$cond`, `$switch`, `$split`, `$concat`, `$dateDiff`.

- Q34. Add a field `ageGroup`: `"young"` (under 25), `"adult"` (25 to 40), `"senior"` (over 40) using `$switch`.
- Q35. Count users per `ageGroup`.
- Q36. Add a field `status` with `"Active"` / `"Inactive"` using `$cond`.
- Q37. Add a field `emailDomain` extracted from `company.email` (hint: `$split` + `$arrayElemAt`).
- Q38. Add a field `initials` from `name` (first letters of first and last name).
- Q39. Add `fullAddress` = `company.location.address` + “, “ + `company.location.country` using `$concat`.
- Q40. Convert `name` to uppercase and add `nameLength` using `$toUpper` and `$strLenCP`.
- Q41. Add `accountAgeYears`: years from `registered` until today (`$dateDiff`, MongoDB 5.0+).

## Level 6: Intermediate analytics

Combining multi-field grouping, conditional sums, double grouping and `$facet`.

- Q42. For each country, find the average age and the number of active users (hint: `$sum` with `$cond`).
- Q43. For each gender and country combination, count users.
- Q44. Find the youngest and oldest user’s name per country (`$sort` + `$first` / `$last`).
- Q45. Find the top 3 oldest users per country (hint: `$group` with `$push` then `$slice`, or `$setWindowFields`).
- Q46. Find the percentage of active users per country.
- Q47. Find countries where the average age is above 30.
- Q48. Find the most popular `favoriteFruit` in each country (group twice).
- Q49. Return a single document with: total users, average age, max age, min age, active count.
- Q50. Use `$facet` to return in one query: count by gender, count by `eyeColor`, and the top 5 countries.

## Level 7: Joins with $lookup

Uses the `authors` and `books` collections.

- Q51. For each book, attach the author details (`$lookup` + `$unwind`).
- Q52. Show only `title`, `genre` and `authorName` for each book (use `$project`).
- Q53. For each author, list all their books (lookup from `authors` into `books`).
- Q54. Count books per author, showing the author name.
- Q55. Count books per genre.
- Q56. Find all books written by authors born before 1900.
- Q57. Find authors who have no books (hint: lookup, then `$match` on an empty array with `$size: 0`).
- Q58. Add a field `authorAge` = 2026 minus `birth_year` to each author.
- Q59. Find the genre with the most books and list the authors in it.
- Q60. Use `$lookup` with pipeline syntax (`let` + `pipeline`) to get only books of genre `"Classic"` for each author.

## Level 8: Advanced

Stages: `$bucket`, `$bucketAuto`, `$setWindowFields`, `$sortByCount`, `$sample`, `$replaceRoot`, `$unset`, `$out` / `$merge`, `$reduce`, `$graphLookup`.

- Q61. Use `$bucket` to group users into age buckets with boundaries `[0, 20, 30, 40, 50, 100]` and count each.
- Q62. Use `$bucketAuto` to split users into 5 age buckets automatically.
- Q63. Use `$setWindowFields` to compute a running total of users by registration date.
- Q64. Use `$setWindowFields` to rank users by age within each country (`$rank` / `$denseRank`).
- Q65. Use `$setWindowFields` for a moving average of age (window of 5 users, sorted by `registered`).
- Q66. Use `$sortByCount` on `favoriteFruit` (shortcut for group + count + sort).
- Q67. Use `$sample` to pick 5 random users.
- Q68. Use `$replaceRoot` to promote `company` to the top level.
- Q69. Use `$unset` or `$project` to remove sensitive fields (`email`, `phone`) from the output.
- Q70. Use `$out` or `$merge` to save a country-wise summary into a new collection `country_stats`.
- Q71. Use `$group` with `$accumulator`, or `$reduce`, to compute a custom metric (e.g. the sum of tag lengths).
- Q72. Conceptual: if users had a `referredBy` field, how would you build the referral chain with `$graphLookup`?

## Level 9: Performance and design

- Q73. Which indexes would speed up Q42 (`country`, `isActive`, `age`)? Create them.
- Q74. Run `.explain("executionStats")` on Q10 and Q28. Compare `COLLSCAN` vs `IXSCAN`.
- Q75. Rewrite Q9 so `$match` runs before `$group`. Does it matter for results? For speed?
- Q76. Why does `$unwind` on `tags` increase the document count? How does it affect `$group` performance?
- Q77. When should you use `allowDiskUse: true`?

# Answers

## Level 1: Basic

### Q1. Find all users who are active (`isActive: true`). Show only `name`, `age`, `gender`.

```javascript
[
  {
    $match: {
      isActive: true,
    },
  },
  {
    $project: {
      name: 1,
      age: 1,
      gender: 1,
    },
  },
];
```

### Q2. Count how many users are female, then how many are male, using `$match` + `$count` (one query each).

```javascript
[
  {
    $match: {
      gender: "male",
    },
  },
  {
    $count: "malesers",
  },
];
```

### Q3. List the 5 oldest users, sorted by age descending.

```javascript
[
  {
    $sort: {
      age: -1,
    },
  },
  {
    $limit: 5,
  },
  {
    $project: {
      name: 1,
      age: 1,
    },
  },
];
```

### Q4. Find users whose `favoriteFruit` is `"banana"` and `age` is greater than 30.

```javascript
[
  {
    $match: {
      favoriteFruit: "banana",
      age: { $gt: 30 },
    },
  },
];
```

### Q5. Show `name` and `company.title` for all users, without `_id`.

```javascript
[
  {
    $project: {
      name: 1,
      "company.title": 1,
      _id: 0,
    },
  },
];
```

### Q6. Find users whose company is located in `"USA"`.

```javascript
[
  {
    $match: {
      "company.location.country": "USA",
    },
  },
];
```

### Q7. Count the total documents in the `users` collection using aggregation.

```javascript
[
  {
    $count: "userDocuments",
  },
];
```

### Q8. Skip the first 10 users and return the next 10 (pagination), sorted by `name`.

```javascript
[
  {
    $sort: {
      name: 1,
    },
  },
  {
    $skip: 10,
  },
  {
    $limit: 10,
  },
];
```

## Level 2: Grouping

### Q9. Count users per gender.

```javascript
[
  {
    $group: {
      _id: "$gender",
      userCountByGender: {
        $sum: 1
      }
    }
  }
]
```

### Q10. Count users per `favoriteFruit`, sorted by count descending.

```javascript
[
  {
    $group: {
      _id: "$favoriteFruit",
      userCountByFavoriteFruit: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      userCountByFavoriteFruit: -1
    }
  }
]
```

### Q11. Find the average age of all users.

```javascript
[
  {
    $group: {
      _id: null,
      averageAge: {
        $avg: "$age"
      }
    }
  }
]
```

### Q12. Find the average age per gender.

```javascript
[
  {
    $group: {
      _id: "$gender",
      averageAge: {
        $avg: "$age"
      }
    }
  }
]
```

### Q13. Find the min, max and average age per `eyeColor`.

```javascript
[
  {
    $group: {
      _id: "$eyeColor",
      minAge: {
        $min: "$age"
      },
      maxAge: {
        $max: "$age"
      },
      avgAge: {
        $avg: "$age"
      }
    }
  }
]
```

### Q14. Count users per country (`company.location.country`), top 5 only.

```javascript
[
  {
    $group: {
      _id: "$company.location.country",
      userCount: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      userCount: -1,
      _id: 1
    }
  },
  {
    $limit: 5
  }
]
```

### Q15. Count active vs inactive users.

```javascript
[
  {
    $group: {
      _id: "$isActive",
      countUser: {
        $sum: 1
      }
    }
  },
  {
    $project: {
      _id: 0,
      status: {
        $cond: ["$_id", "Active", "Inactive"]
      },
      countUser: 1
    }
  }
]
```

### Q16. Count users per company title, showing only companies with more than 1 user.

```javascript
[
  {
    $group: {
      _id: "$company.title",
      countUser: {
        $sum: 1
      }
    }
  },
  {
    $match: {
      countUser: { $gt: 1 }
    }
  }
]
```

### Q17. For each country, get a list of all user names (`$push`).

```javascript
[
  {
    $group: {
      _id: "$company.location.country",
      user: {
        $push: "$name"
      }
    }
  }
]
```

### Q18. For each `favoriteFruit`, get the unique eye colors (`$addToSet`).

```javascript
[
  {
    $group: {
      _id: "$favoriteFruit",
      uniqueEyeColor: {
        $addToSet: "$eyeColor"
      }
    }
  }
]
```
## Level 3: Date operations

### Q19. Count users registered per year (`$year` on `registered`).

```javascript
[
  {
    $group: {
      _id: { $year: "$registered" },
      totalUser: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      _id: 1
    }
  }
]
```

### Q20. Count users registered per month (`$month`), sorted by month.

```javascript
[
  {
    $group: {
      _id: { $month: "$registered" },
      totalUser: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      _id: 1
    }
  }
]
```

### Q21. Count users registered per `"YYYY-MM"` using `$dateToString`.

```javascript
[
  {
    $group: {
      _id: {
        $dateToString: {
          format: "%Y-%m",
          date: "$registered"
        }
      },
      totalUser: {
        $sum: 1
      }
    }
  }
]
```

### Q22. Find the earliest and latest registration date.

```javascript
[
  {
    $group: {
      _id: null,
      earliestUser: {
        $min: "$registered"
      },
      latestUser: {
        $max: "$registered"
      }
    }
  }
]
```

### Q23. Find users registered between 2016 and 2018.

```javascript
[
  {
    $match: {
      registered: {
        $gte: new Date("2016-01-01T00:00:00Z"),
        $lt: new Date("2019-01-01T00:00:00Z")
      }
    }
  }
]
```

### Q24. Find the year in which the most users registered.

```javascript
// variation 1
[
  {
    $group: {
      _id: {
        $dateToString: {
          format: "%Y",
          date: "$registered"
        }
      },
      totalUser: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      totalUser: -1
    }
  }
]

// variation 2
[
  {
    $group: {
      _id: {
        $year: "$registered"
      },
      totalUser: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      totalUser: -1,
      _id: 1
    }
  },
  {
    $limit: 1
  }
]
```

### Q25. Find the average age of users per registration year.

```javascript
[
  {
    $group: {
      _id: {
        $year: "$registered"
      },
      averageAge: {
        $avg: "$age"
      }
    }
  },
  {
    $addFields: {
      averageAge: { $round: ["$averageAge", 1] }
    }
  }
]
```
## Level 4: Arrays

### Q26. Add a field tagCount with the number of tags per user ($size).

```javascript
[
  { 
    $addFields: { 
      tagCount: { 
        $size: "$tags" 
      } 
    } 
  }
]
```

### Q27. Find users having more than 4 tags.

```javascript
[
  {
    $addFields: {
      tagCount: {
        $size: "$tags"
      }
    }
  },
  {
    $match: {
      tagCount: { $gt: 4 }
    }
  }
]
```

### Q28. Find the most common tag across all users ($unwind + $group).

```javascript
[
  { $unwind: "$tags" },
  {
    $group: {
      _id: "$tags",
      count: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      count: -1
    }
  },
  {
    $limit: 1
  }
]
```

### Q29. Find the top 10 tags with their counts.

```javascript
[
  { $unwind: "$tags" },
  {
    $group: {
      _id: "$tags",
      count: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      count: -1
    }
  },
  {
    $limit: 10
  }
]
```

### Q30. Find users who have the tag "ad" (use $match on the array).

```javascript
[
  {
    $match: {
      tags: "ad"
    }
  }
]
```

### Q31. Find users with duplicate tags in their array (e.g. "consequat" twice). Hint: compare $size of tags with the size of its $setUnion.

```javascript
[
  {
    $match: {
      tags: { $type: "array" },
      $expr: {
        $gt: [
          { $size: "$tags" },
          { $size: { $setUnion: ["$tags", []] } }
        ]
      }
    }
  }
]

//==================================================================

[
  {
    $match: {
      tags: { $type: "array" },
      $expr: {
        $gt: [
          { $size: "$tags" },
          { $size: { $setUnion: ["$tags", []] } }
        ]
      }
    }
  },
  {
    $project: {
      name: 1,
      tags: 1,
      totalTags: { $size: "$tags" },
      uniqueTags: {
        $size: { $setUnion: ["$tags", []] }
      }
    }
  }
]
```

### Q32. For each tag, list the distinct countries where it appears.

```javascript
[
  {
    $unwind: "$tags"
  },
  {
    $group: {
      _id: "$tags",
      countries: {
        $addToSet: "$company.location.country"
      },
      count: {
        $sum: 1
      }
    }
  }
]
```

### Q33. Find which tag is most popular among female users only.

```javascript
[
  {
    $match: {
      gender: "female"
    }
  },
  {
    $unwind: "$tags"
  },
  {
    $group: {
      _id: "$tags",
      count: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      count: -1
    }
  },
  {
    $limit: 1
  }
]
```
