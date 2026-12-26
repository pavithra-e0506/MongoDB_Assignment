# FleetGo – MongoDB Practical Assignment
**Name:** Pavithra E  
**Database:** `fleetgo_rental`  
**Collection:** `vehicles`  
**MongoDB Shell:** mongosh 2.14.4

## Project Overview
This assignment demonstrates MongoDB CRUD operations using a FleetGo vehicle rental database operating across Chennai, Coimbatore, and Bengaluru.

The practical covers:
- Database and collection creation
- Document insertion
- Read operations and query operators
- Embedded documents and arrays
- Projection, sorting and pagination
- Update, replacement and upsert
- Delete operations and final verification

---

# Section A – Database Creation and Insertion

## Q1. Create database and collection

```javascript
show dbs
use fleetgo_rental
db.createCollection("vehicles")
show collections
```

<img width="665" height="352" alt="Screenshot 2026-12-26 070426" src="https://github.com/user-attachments/assets/577d4387-b0a8-4471-883b-1ce67a097590" />
<img width="363" height="500" alt="Screenshot 2026-12-26 070514" src="https://github.com/user-attachments/assets/32e2586a-f839-45f8-bb68-0ecdc17f1e77" />


**Expected:** Database `fleetgo_rental` and collection `vehicles` are created.

## Q2. Insert V101 using insertOne()

```javascript
db.vehicles.insertOne({
    vehicleId: "V101",
    name: "Swift",
    category: "Hatchback",
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: {
        code: "CHN-01",
        city: "Chennai"
    },
    specifications: {
        seats: 5,
        fuel: "Petrol",
        transmission: "Manual"
    },
    tags: ["budget", "city"],
    pickupSlots: [
        { shift: "Morning", units: 4 },
        { shift: "Evening", units: 2 }
    ],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
})

db.vehicles.findOne({ vehicleId: "V101" })
```
<img width="910" height="532" alt="Screenshot 2026-12-26 070629" src="https://github.com/user-attachments/assets/e3aad988-af39-46b9-abdf-4442911d92cb" />
<img width="1345" height="460" alt="image" src="https://github.com/user-attachments/assets/8c9aa103-d035-49f1-9986-cedf90d6b70a" />


**Expected:** One document inserted successfully.

## Q3. Insert V102 to V110 using insertMany()

```javascript
db.vehicles.insertMany([
    {
        vehicleId: "V102",
        name: "Baleno",
        category: "Hatchback",
        dailyRate: 1600,
        availableUnits: 4,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
        tags: ["budget", "city"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 4 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V103",
        name: "City",
        category: "Sedan",
        dailyRate: 2200,
        availableUnits: 3,
        active: true,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
        tags: ["business", "city"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 1 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V104",
        name: "Verna",
        category: "Sedan",
        dailyRate: 2400,
        availableUnits: 0,
        active: false,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
        tags: ["business", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 0 }
        ],
        insuranceIncluded: false,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V105",
        name: "Creta",
        category: "SUV",
        dailyRate: 2800,
        availableUnits: 5,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 5, fuel: "Diesel", transmission: "Automatic" },
        tags: ["family", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 3 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V106",
        name: "Seltos",
        category: "SUV",
        dailyRate: 2800,
        availableUnits: 2,
        active: true,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Diesel", transmission: "Manual" },
        tags: ["family", "business"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V107",
        name: "Innova",
        category: "Van",
        dailyRate: 3800,
        availableUnits: 4,
        active: true,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 7, fuel: "Diesel", transmission: "Automatic" },
        tags: ["family", "airport"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V108",
        name: "Ertiga",
        category: "Van",
        dailyRate: 2600,
        availableUnits: 1,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 7, fuel: "Petrol", transmission: "Manual" },
        tags: ["family", "budget"],
        pickupSlots: [
            { shift: "Morning", units: 1 },
            { shift: "Evening", units: 0 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V109",
        name: "Nexon EV",
        category: "SUV",
        dailyRate: 3000,
        availableUnits: 3,
        active: true,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
        tags: ["eco", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 1 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V110",
        name: "Tiago EV",
        category: "Hatchback",
        dailyRate: 1800,
        availableUnits: 0,
        active: false,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
        tags: ["eco", "budget"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 0 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    }
])

```

<img width="923" height="965" alt="Screenshot 2026-12-26 070953" src="https://github.com/user-attachments/assets/e40d8ba0-8a00-4090-b9ea-50e3b3189267" />
<img width="951" height="962" alt="Screenshot 2026-12-26 071011" src="https://github.com/user-attachments/assets/c755b69f-f6bc-44a4-9b24-f27ef9d6aa15" />
<img width="990" height="951" alt="Screenshot 2026-12-26 071026" src="https://github.com/user-attachments/assets/f7ef01e4-0c90-46c4-a3c5-635b8442d361" />
<img width="972" height="910" alt="Screenshot 2026-12-26 071055" src="https://github.com/user-attachments/assets/b4c98ff6-09bd-495d-aeda-c116e8850808" />

**Verify:**
```javascript

db.vehicles.find()
db.vehicles.countDocuments()
```


<img width="936" height="938" alt="Screenshot 2026-12-26 071343" src="https://github.com/user-attachments/assets/b8455775-a4cd-4152-b034-4d5d634b9f89" />
<img width="938" height="928" alt="Screenshot 2026-12-26 071507" src="https://github.com/user-attachments/assets/5cb5a270-815d-4359-8ff2-f9e83206ae82" />
<img width="928" height="941" alt="Screenshot 2026-12-26 071530" src="https://github.com/user-attachments/assets/36f1a6df-b8c1-457b-be8e-258069d7b777" />
<img width="931" height="677" alt="Screenshot 2026-12-26 071544" src="https://github.com/user-attachments/assets/6dfcb995-e81b-458b-a57e-ea09566e82ea" />
<img width="513" height="42" alt="Screenshot 2026-12-26 071553" src="https://github.com/user-attachments/assets/eb978ac1-db37-44e3-bbef-b43ddde70a51" />

**Expected:** Nine documents inserted. Total documents: 10.

## Q4. Verify V105 in MongoDB

```javascript
db.vehicles.findOne({ vehicleId: "V105" })
```
<img width="917" height="337" alt="Screenshot 2026-12-26 071616" src="https://github.com/user-attachments/assets/0d98b227-d5ce-41cd-8685-e7c361da2bdf" />

In MongoDB Compass, use this filter:

```javascript
{ vehicleId: "V105" }
```
<img width="1350" height="487" alt="Screenshot 2026-12-26 091656" src="https://github.com/user-attachments/assets/14578880-5c24-43a9-9cf2-590a9e967620" />

**Expected:** V105 – Creta document is displayed.

---

# Section B – Read Operations and Filters

## Q5. Equality and inequality

```javascript
db.vehicles.find({ category: { $eq: "SUV" } })

db.vehicles.find({ category: { $ne: "SUV" } })
```
<img width="898" height="918" alt="Screenshot 2026-12-26 072018" src="https://github.com/user-attachments/assets/765d1417-1e55-40ca-aaa4-b1aae803d3fb" />
<img width="860" height="898" alt="Screenshot 2026-12-26 072141" src="https://github.com/user-attachments/assets/15851027-ca83-4ecd-b37a-b93fe59bcdf4" />
<img width="872" height="948" alt="Screenshot 2026-12-26 072157" src="https://github.com/user-attachments/assets/43c47a7b-3dfe-455d-a076-19b9fdb2f574" />
<img width="871" height="310" alt="Screenshot 2026-12-26 072210" src="https://github.com/user-attachments/assets/834b64df-06f1-49bd-89cd-d7241439744e" />


**Expected counts:** 3 and 7.

## Q6. Greater than and greater than or equal to

```javascript
db.vehicles.find({ dailyRate: { $gt: 2400 } })

db.vehicles.find({ dailyRate: { $gte: 2800 } })
```
<img width="896" height="898" alt="Screenshot 2026-12-26 072240" src="https://github.com/user-attachments/assets/2a8fb69f-c239-4f55-bc0c-58c353e8c4fb" />
<img width="875" height="577" alt="Screenshot 2026-12-26 072301" src="https://github.com/user-attachments/assets/b00dd2e6-8b60-4f03-96f4-2f244894b307" />
<img width="931" height="930" alt="Screenshot 2026-12-26 072330" src="https://github.com/user-attachments/assets/22efb16a-6db6-41e2-b61f-ab802b616f0f" />
<img width="941" height="506" alt="Screenshot 2026-12-26 072350" src="https://github.com/user-attachments/assets/fe27916b-7d1e-4a38-a3bd-da93e328aa0c" />


**Expected counts:** 5 and 4.

## Q7. Less than and less than or equal to

```javascript
db.vehicles.find({ availableUnits: { $lt: 3 } })

db.vehicles.find({ availableUnits: { $lte: 1 } })
```
<img width="855" height="923" alt="Screenshot 2026-12-26 072555" src="https://github.com/user-attachments/assets/07151e82-89d7-41bd-8ef5-589aa636cb88" />
<img width="806" height="696" alt="Screenshot 2026-12-26 072616" src="https://github.com/user-attachments/assets/3e54c5ed-a9f9-4863-ae87-ba9e0d2b4c6d" />


**Expected counts:** 4 and 3.

## Q8. Range query using $gte and $lte

```javascript
db.vehicles.find({
    dailyRate: {
        $gte: 1600,
        $lte: 2800
    }
})
```

<img width="865" height="930" alt="Screenshot 2026-12-26 072714" src="https://github.com/user-attachments/assets/413cb7ab-26fc-424b-8a58-efabcfbedc8d" />
<img width="830" height="753" alt="Screenshot 2026-12-26 072739" src="https://github.com/user-attachments/assets/1eb9e410-b4c2-47b8-b194-ac40a372f19a" />

**Expected count:** 6.

## Q9. Using $in and $nin

```javascript
db.vehicles.find({
    category: { $in: ["Hatchback", "Sedan"] }
})

db.vehicles.find({
    category: { $nin: ["Hatchback", "Sedan"] }
})
```

<img width="772" height="913" alt="Screenshot 2026-12-26 072938" src="https://github.com/user-attachments/assets/24037268-31bc-4e4a-b5bf-7a1dd9e3d0ef" />
<img width="783" height="926" alt="Screenshot 2026-12-26 073016" src="https://github.com/user-attachments/assets/e0db8e09-3869-4a75-afde-66250787088f" />


**Expected counts:** 4 and 6.

## Q10. Using $and

```javascript
db.vehicles.find({
    $and: [
        { active: true },
        { dailyRate: { $lte: 2800 } },
        { availableUnits: { $gte: 2 } }
    ]
})
```

<img width="642" height="841" alt="Screenshot 2026-12-26 073153" src="https://github.com/user-attachments/assets/c2c64d5c-ef55-4c42-8c6d-44ef9dc2b222" />

**Expected count:** 5.

## Q11. Using $or

```javascript
db.vehicles.find({
    $or: [
        { active: false },
        { dailyRate: { $lt: 1500 } }
    ]
})
```

<img width="717" height="752" alt="Screenshot 2026-12-26 073224" src="https://github.com/user-attachments/assets/9ff63736-bf7c-4d52-a095-5a236684db68" />

**Expected count:** 3.

## Q12. Using regular expressions

```javascript
db.vehicles.find({
    name: { $regex: "^s", $options: "i" }
})

db.vehicles.find({
    name: { $regex: "EV$" }
})
```
<img width="640" height="477" alt="Screenshot 2026-12-26 073326" src="https://github.com/user-attachments/assets/88fa371d-94fa-4bf0-930c-2296571a2fcf" />
<img width="730" height="488" alt="Screenshot 2026-12-26 073349" src="https://github.com/user-attachments/assets/a80ce12a-6497-4e9a-94c1-f2fabee214d3" />


**Expected counts:** 2 and 2.

## Q13. Checking field existence

```javascript
db.vehicles.find({
    insuranceIncluded: { $exists: true }
})

db.vehicles.find({
    insuranceIncluded: { $exists: false }
})

```

<img width="755" height="953" alt="Screenshot 2026-12-26 073538" src="https://github.com/user-attachments/assets/d2feb3b2-2782-45cd-86dd-04b6f05f384f" />
<img width="675" height="631" alt="Screenshot 2026-12-26 073700" src="https://github.com/user-attachments/assets/fe8986af-d665-49af-994e-f6f392231660" />

**Expected counts:** 7 and 3.

---

# Section C – Embedded Documents and Arrays

## Q14. Query nested branch city

```javascript
db.vehicles.find(
    { "branch.city": "Chennai" },
    { vehicleId: 1, name: 1, branch: 1, _id: 0 }
)
```

<img width="427" height="367" alt="Screenshot 2026-12-26 073739" src="https://github.com/user-attachments/assets/3264ae1f-a4b8-42ad-ab6c-08368e309ffb" />


## Q15. Query nested specifications

```javascript
db.vehicles.find({
    "specifications.seats": { $gte: 7 },
    "specifications.transmission": "Automatic"
})
```

<img width="825" height="382" alt="Screenshot 2026-12-26 073814" src="https://github.com/user-attachments/assets/b74c2d63-b9ad-4490-94f3-d4ccefaa1e93" />

**Expected:** V107 – Innova.

## Q16. Find electric vehicles with available units

```javascript
db.vehicles.find({
    "specifications.fuel": "Electric",
    availableUnits: { $gte: 1 }
}).sort({ dailyRate: 1 })
```

<img width="825" height="363" alt="Screenshot 2026-12-26 073836" src="https://github.com/user-attachments/assets/15863c82-a7e4-482c-9f9d-3a6d44e077d7" />

**Expected:** V109 – Nexon EV.

## Q17. Query arrays using direct match and $all

```javascript
db.vehicles.find({ tags: "family" })

db.vehicles.find({
    tags: { $all: ["family", "premium"] }
})
```

<img width="815" height="943" alt="Screenshot 2026-12-26 073902" src="https://github.com/user-attachments/assets/fc41e067-6b4c-49be-bf96-4eb4c8989a68" />
<img width="707" height="287" alt="Screenshot 2026-12-26 073924" src="https://github.com/user-attachments/assets/300497e8-6ad8-445b-adce-cf015ea8366e" />

**Expected counts:** 4 and 1.

## Q18. Query arrays using $in

```javascript
db.vehicles.find({
    tags: { $in: ["eco", "budget", "airport"] }
})
```

<img width="783" height="920" alt="Screenshot 2026-12-26 073955" src="https://github.com/user-attachments/assets/e6ec0805-16c3-41d2-a217-b2be7afac237" />
<img width="746" height="472" alt="Screenshot 2026-12-26 074007" src="https://github.com/user-attachments/assets/1bf5f3b0-8714-449d-afcf-85a5d308eed7" />

**Expected count:** 6.

## Q19. Use $elemMatch for Morning pickup slots

```javascript
db.vehicles.find({
    pickupSlots: {
        $elemMatch: {
            shift: "Morning",
            units: { $gte: 1 }
        }
    }
})
```

<img width="806" height="917" alt="Screenshot 2026-12-26 074145" src="https://github.com/user-attachments/assets/91fcb21f-5e84-4918-b2f1-592ba9e3841e" />
<img width="680" height="426" alt="Screenshot 2026-12-26 074206" src="https://github.com/user-attachments/assets/13b6085c-533d-4522-8a9c-5d350404db07" />

**Expected count:** 6.

## Q20. Use $elemMatch for Evening pickup slots

```javascript
db.vehicles.find({
    pickupSlots: {
        $elemMatch: {
            shift: "Evening",
            units: { $gte: 2 }
        }
    }
})
```

<img width="553" height="822" alt="Screenshot 2026-12-26 074344" src="https://github.com/user-attachments/assets/88d6e6ac-a8a4-4e16-8342-d0b151c5b042" />

**Expected count:** 5.

**Why V102 does not qualify for Q19:**  
V102 has `{ shift: "Morning", units: 0 }` and `{ shift: "Evening", units: 4 }`. Because Q19 uses `$elemMatch`, both conditions (`shift: "Morning"` and `units >= 1`) must be satisfied by the same embedded document inside `pickupSlots`.

---

# Section D – Projection, Sorting and Pagination

## Q21. Display selected fields

```javascript
db.vehicles.find(
    { active: true },
    { vehicleId: 1, name: 1, dailyRate: 1, _id: 0 }
)
```

<img width="632" height="271" alt="Screenshot 2026-12-26 074452" src="https://github.com/user-attachments/assets/35d9c089-a12c-4577-a04a-434f37f6e051" />

**Expected count:** 8.

## Q22. Exclude selected fields

```javascript
db.vehicles.find(
    {},
    { tags: 0, pickupSlots: 0 }
)
```

<img width="810" height="946" alt="Screenshot 2026-12-26 074712" src="https://github.com/user-attachments/assets/47c3cf22-70ae-47d8-8f4b-1649f5836987" />
<img width="758" height="947" alt="Screenshot 2026-12-26 074737" src="https://github.com/user-attachments/assets/1d5d856a-d257-47cd-9ef5-60085954baeb" />

**Expected:** All 10 documents without `tags` and `pickupSlots`.

## Q23. Projection with nested fields

```javascript
db.vehicles.find(
    { availableUnits: { $gte: 3 } },
    {
        name: 1,
        "branch.city": 1,
        "specifications.seats": 1,
        _id: 0
    }
)
```

<img width="825" height="616" alt="Screenshot 2026-12-26 074807" src="https://github.com/user-attachments/assets/097ef9a2-d50b-468e-9252-d7fe4deb5d53" />

**Expected count:** 5.

## Q24. Sort active vehicles by daily rate

```javascript
db.vehicles.find({ active: true })
    .sort({ dailyRate: -1, vehicleId: 1 })
```

<img width="807" height="947" alt="Screenshot 2026-12-26 074855" src="https://github.com/user-attachments/assets/a78f5f18-ca22-4ab4-8ac9-1271e0197625" />
<img width="802" height="828" alt="Screenshot 2026-12-26 074914" src="https://github.com/user-attachments/assets/9d5e7868-5e6b-4bac-808b-fe9bb0f6ad1c" />

**Expected:** 8 active vehicles in descending daily-rate order.

## Q25. Display the three cheapest available active vehicles

```javascript
db.vehicles.find(
    {
        active: true,
        availableUnits: { $gt: 0 }
    },
    {
        vehicleId: 1,
        name: 1,
        dailyRate: 1,
        availableUnits: 1,
        _id: 0
    }
).sort({ dailyRate: 1, vehicleId: 1 }).limit(3)
```

<img width="818" height="327" alt="Screenshot 2026-12-26 075007" src="https://github.com/user-attachments/assets/26e010eb-8fa0-45a4-a056-30fef831036c" />

**Expected:** V101, V102 and V108.

## Q26. Pagination using skip() and limit()

**Page 1:**

```javascript
db.vehicles.find({ active: true })
    .sort({ dailyRate: 1, vehicleId: 1 })
    .skip(0)
    .limit(3)
```

<img width="890" height="852" alt="Screenshot 2026-12-26 075041" src="https://github.com/user-attachments/assets/37361993-f8a6-45d9-b4a2-e413a3d9a412" />

**Page 2:**

```javascript
db.vehicles.find({ active: true })
    .sort({ dailyRate: 1, vehicleId: 1 })
    .skip(3)
    .limit(3)
```

<img width="811" height="855" alt="Screenshot 2026-12-26 075103" src="https://github.com/user-attachments/assets/4be8ec97-a858-4a7c-894d-48f2a608886e" />

**Expected:**
- Page 1: V101, V102, V103.
- Page 2: V108, V106, V105.

---

# Section E – Update, Replacement and Upsert

## Q27. Update individual fields using $set

```javascript
db.vehicles.updateOne(
    { vehicleId: "V103" },
    { $set: { dailyRate: 2350 } }
)

db.vehicles.updateOne(
    { vehicleId: "V105" },
    { $set: { "specifications.transmission": "Manual" } }
)

db.vehicles.find({
    vehicleId: { $in: ["V103", "V105"] }
}).pretty()
```

<img width="911" height="925" alt="Screenshot 2026-12-26 075355" src="https://github.com/user-attachments/assets/7bebac72-1a08-444c-bdae-ca48d4e4cea7" />

**Expected:**
- V103 `dailyRate` becomes 2350.
- V105 `specifications.transmission` becomes Manual.

## Q28. Update multiple documents using updateMany()

**Preview Coimbatore vehicles:**

```javascript
db.vehicles.find({ "branch.city": "Coimbatore" })
```

<img width="823" height="825" alt="Screenshot 2026-12-26 075511" src="https://github.com/user-attachments/assets/8555504f-8862-4c4e-8bd5-0227007e64f0" />

**Deactivate:**

```javascript
db.vehicles.updateMany(
    { "branch.city": "Coimbatore" },
    { $set: { active: false } }
)
```

<img width="511" height="186" alt="Screenshot 2026-12-26 075616" src="https://github.com/user-attachments/assets/f234b3a2-4982-445d-8ac6-d8b8381bb857" />

**Verify:**

```javascript
db.vehicles.find({ "branch.city": "Coimbatore" })
```

<img width="937" height="923" alt="Screenshot 2026-12-26 075713" src="https://github.com/user-attachments/assets/b27fa7ef-511d-4165-93d7-dc60934a061a" />

**Reactivate:**

```javascript
db.vehicles.updateMany(
    { "branch.city": "Coimbatore" },
    { $set: { active: true } }
)
```

<img width="387" height="190" alt="Screenshot 2026-12-26 075731" src="https://github.com/user-attachments/assets/5b274efc-2e1c-4a5c-8b0f-baa24758d85a" />

**Final verification:**

```javascript
db.vehicles.find({ "branch.city": "Coimbatore" })
```

<img width="1210" height="147" alt="Screenshot 2026-12-26 075839" src="https://github.com/user-attachments/assets/c7ed54f6-86f2-48e4-84be-0e20a5bc7fe3" />

**Expected:** Coimbatore vehicles are deactivated and then reactivated.

## Q29. Increment and decrement using $inc

```javascript
db.vehicles.findOne(
    { vehicleId: "V101" },
    { vehicleId: 1, availableUnits: 1, pickupSlots: 1 }
)

db.vehicles.updateOne(
    { vehicleId: "V101" },
    { $inc: { availableUnits: 2 } }
)

db.vehicles.updateOne(
    {
        vehicleId: "V101",
        availableUnits: { $gte: 1 }
    },
    { $inc: { availableUnits: -1 } }
)

db.vehicles.findOne(
    { vehicleId: "V101" },
    { vehicleId: 1, availableUnits: 1, pickupSlots: 1 }
)
```
<img width="1240" height="497" alt="Screenshot 2026-12-26 080013" src="https://github.com/user-attachments/assets/94cb5c6d-ba2e-4de8-88ec-129328b31162" />


**Expected:** V101 `availableUnits` changes from 6 to 8 and then to 7. Pickup slots remain unchanged.

## Q30. Modify arrays and remove a field

```javascript
db.vehicles.updateOne(
    { vehicleId: "V107" },
    { $push: { tags: "weekend" } }
)

db.vehicles.updateOne(
    { vehicleId: "V108" },
    { $pull: { tags: "budget" } }
)

db.vehicles.updateOne(
    { vehicleId: "V104" },
    { $unset: { insuranceIncluded: "" } }
)

db.vehicles.find({
    vehicleId: { $in: ["V107", "V108", "V104"] }
}).pretty()
```

<img width="1087" height="836" alt="Screenshot 2026-12-26 080106" src="https://github.com/user-attachments/assets/50f27808-7620-435c-a31c-4b1dbf9c9ad7" />
<img width="742" height="631" alt="Screenshot 2026-12-26 080159" src="https://github.com/user-attachments/assets/5143e835-484e-48a1-abd2-02901ad9287b" />
<img width="1042" height="872" alt="Screenshot 2026-12-26 080218" src="https://github.com/user-attachments/assets/a9185569-b579-43a4-824f-e51d64ab9262" />

**Expected:**
- V107 gets the `weekend` tag.
- V108 loses the `budget` tag.
- V104 loses the `insuranceIncluded` field.

## Q31. Replace a complete document using replaceOne()

```javascript
db.vehicles.findOne({ vehicleId: "V110" })

db.vehicles.replaceOne(
    { vehicleId: "V110" },
    {
        vehicleId: "V110",
        name: "Tiago EV Plus",
        category: "Hatchback",
        dailyRate: 1950,
        availableUnits: 2,
        active: true,
        branch: {
            code: "CHN-01",
            city: "Chennai"
        },
        specifications: {
            seats: 5,
            fuel: "Electric",
            transmission: "Automatic"
        },
        tags: ["eco", "city"],
        pickupSlots: [
            { shift: "Morning", units: 1 },
            { shift: "Evening", units: 1 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    }
)

db.vehicles.findOne({ vehicleId: "V110" })
```
<img width="865" height="842" alt="Screenshot 2026-12-26 080411" src="https://github.com/user-attachments/assets/e8c90900-f4f5-4de4-b98b-078201cdd015" />


**Expected:** V110 is replaced with the new Tiago EV Plus document.

## Q32. Insert or update using upsert

**First upsert – insert V111:**

```javascript
db.vehicles.updateOne(
    { vehicleId: "V111" },
    {
        $set: {
            name: "Aura",
            category: "Sedan",
            dailyRate: 1900,
            availableUnits: 2,
            active: true,
            branch: {
                code: "CBE-01",
                city: "Coimbatore"
            },
            specifications: {
                seats: 5,
                fuel: "Petrol",
                transmission: "Manual"
            },
            tags: ["budget", "city"],
            pickupSlots: [
                { shift: "Morning", units: 1 },
                { shift: "Evening", units: 1 }
            ],
            insuranceIncluded: true
        },
        $setOnInsert: {
            createdAt: new Date()
        }
    },
    { upsert: true }
)
```

<img width="867" height="822" alt="Screenshot 2026-12-26 080509" src="https://github.com/user-attachments/assets/6465d3f0-22a0-4b5a-bd21-224c96513d5c" />

**Second upsert – update V111:**

```javascript
db.vehicles.updateOne(
    { vehicleId: "V111" },
    {
        $set: {
            name: "Aura",
            category: "Sedan",
            dailyRate: 2000,
            availableUnits: 2,
            active: true,
            branch: {
                code: "CBE-01",
                city: "Coimbatore"
            },
            specifications: {
                seats: 5,
                fuel: "Petrol",
                transmission: "Manual"
            },
            tags: ["budget", "city"],
            pickupSlots: [
                { shift: "Morning", units: 1 },
                { shift: "Evening", units: 1 }
            ],
            insuranceIncluded: true
        },
        $setOnInsert: {
            createdAt: new Date()
        }
    },
    { upsert: true }
)
```

<img width="737" height="547" alt="image" src="https://github.com/user-attachments/assets/7000da6a-8771-4ca7-9287-b12aa670f34b" />

**Verify:**

```javascript
db.vehicles.findOne({ vehicleId: "V111" })
db.vehicles.countDocuments({ vehicleId: "V111" })
```

<img width="787" height="302" alt="image" src="https://github.com/user-attachments/assets/b816e825-47c9-4786-8f68-534802f1269e" />

**Expected:** Only one V111 document exists, with `dailyRate` 2000 and original `createdAt` unchanged.

---

# Section F – Delete Operations and Final Verification

## Q33. Delete one document using deleteOne()

**Preview, Delete & Verify:**

```javascript
db.vehicles.findOne({ vehicleId: "V104" })

db.vehicles.deleteOne({ vehicleId: "V104" })

db.vehicles.findOne({ vehicleId: "V104" })

```

<img width="800" height="323" alt="Screenshot 2026-12-26 080656" src="https://github.com/user-attachments/assets/9963779f-f2ed-4cb6-b6b5-8ebc80e03562" />


**Expected:** One document deleted. Verification returns `null`.

## Q34. Delete multiple documents using deleteMany()

**Preview:**

```javascript
db.vehicles.find({
    vehicleId: { $in: ["V102", "V106"] }
})

db.vehicles.deleteMany({
    vehicleId: { $in: ["V102", "V106"] }
})

db.vehicles.find({
    vehicleId: { $in: ["V102", "V106"] }
})
```

<img width="885" height="680" alt="Screenshot 2026-12-26 080756" src="https://github.com/user-attachments/assets/3aa75832-ec26-40d8-a8ec-bbb5d76a525e" />

**Expected:** Two documents deleted. No matching documents remain.

## Q35. Final collection verification

**Check total document count:**

```javascript
db.vehicles.countDocuments()
```

<img width="496" height="32" alt="image" src="https://github.com/user-attachments/assets/6ba4c2e0-f03f-4d7e-81a5-656ccb86bd11" />

**Verify the updated and retained vehicles:**

```javascript
db.vehicles.find({
    vehicleId: {
        $in: ["V101", "V103", "V105", "V107", "V108", "V110", "V111"]
    }
}).pretty()
```

<img width="797" height="752" alt="Screenshot 2026-12-26 080940" src="https://github.com/user-attachments/assets/44ac450b-5e6c-4777-80d5-70de0f46d925" />
<img width="920" height="890" alt="Screenshot 2026-12-26 080956" src="https://github.com/user-attachments/assets/7f4166ef-58f2-4d66-bfa9-541f343d6402" />

**Verify deleted vehicles:**

```javascript
db.vehicles.find({
    vehicleId: {
        $in: ["V102", "V104", "V106"]
    }
})
```

<img width="517" height="91" alt="image" src="https://github.com/user-attachments/assets/09f186e3-493d-4c03-bfe6-162d0d0a8e80" />

**Display all remaining vehicles:**

```javascript
db.vehicles.find().sort({ vehicleId: 1 }).pretty()
```

<img width="947" height="922" alt="Screenshot 2026-12-26 091124" src="https://github.com/user-attachments/assets/78a7bd35-49f8-468c-861f-88903fe575f2" />
<img width="970" height="891" alt="Screenshot 2026-12-26 091138" src="https://github.com/user-attachments/assets/f2a64443-968f-4b41-8de4-599e2fdada46" />

**Expected final count:** 8 documents.

### Final retained vehicle IDs

| Vehicle ID | Vehicle Name |
| :--- | :--- |
| V101 | Swift |
| V103 | City |
| V105 | Creta |
| V107 | Innova |
| V108 | Ertiga |
| V109 | Nexon EV |
| V110 | Tiago EV Plus |
| V111 | Aura |

### Final modifications

- V101 `availableUnits`: 7
- V103 `dailyRate`: 2350
- V105 `transmission`: Manual
- V107 `tags` include `weekend`
- V108 `tags` exclude `budget`
- V110 replaced with Tiago EV Plus
- V111 inserted and updated with `dailyRate` 2000
- V102, V104 and V106 deleted

---

# Written Explanations

- **Same-element array matching (`$elemMatch`):** When querying an array of embedded documents (such as `pickupSlots`), writing separate dot-notation conditions matches if *any* element satisfies the first condition and *any* (possibly different) element satisfies the second. Using `$elemMatch` enforces that all conditions must be satisfied by the same single array element—which is why V102 (Morning: 0, Evening: 4) does not qualify for Q19.
- **Effect of projection:** Projection controls which fields are returned in the query result without modifying the stored documents. Inclusion projection (`1`) returns only the specified fields (plus `_id` unless explicitly excluded with `_id: 0`). Exclusion projection (`0`) returns all fields except the excluded ones. This reduces payload size and hides unnecessary fields.
- **Partial update vs. document replacement:** A partial update (`updateOne`/`updateMany` with operators such as `$set`, `$inc`, `$push`, `$pull`, `$unset`) modifies only the targeted fields and leaves all other fields intact. Document replacement (`replaceOne`) overwrites the entire document with the new document provided (preserving only the original `_id`), meaning any field omitted from the replacement document is removed.

---

# Final Result
Successfully completed the FleetGo MongoDB Practical Assignment covering all 35 questions.

**Final database:** `fleetgo_rental`  
**Final collection:** `vehicles`  
**Final document count:** 8  
**Status:** All 35 questions completed.
