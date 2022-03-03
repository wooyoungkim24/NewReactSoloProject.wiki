[Database Picture](https://dbdiagram.io/d/6200174085022f4ee548241d)


```
Table Users {
  id integer [primary key]
  email email [not null, unique]
  hashedPassword string [not null]
  userName string [unique, not null]
 
  createdAt timestamp
  updatedAt timestamp
}

// Table Reviews {
//   id integer [primary key]
//   title string [not null, unique]
//   reviewText text [not null]
//   rating integer [not null]
//   businessId integer [not null]
//   userId integer [not null]
//   createdAt timestamp
//   updatedAt timestamp
// }

Table Spots {
  id integer [primary key]
  userId integer
  title string
  description string
  costPerNight string
  address string
  city string
  
  createdAt timestamp
  updatedAt timestamp
}

Table SpotTypes {
  id integer [primary key]
  spotId integer
  Apartment boolean
  House boolean
  SecondaryUnit boolean
  BnB boolean
}

Table ApartmentSpotTypes{
  id integer [primary key]
  spotId integer
  Rental boolean
  Condo boolean
  Loft boolean 
  VacationHome boolean
}

Table HouseSpotTypes{
  id integer [primary key]
  spotId integer
  Residential boolean
  Cabin boolean 
  Villa boolean
  Townhouse boolean
}
Table SecondarySpotTypes{
  id integer [primary key]
  spotId integer
  Guesthouse boolean
  GuestSuite boolean 
  FarmStay boolean
  VacationHome boolean
}
Table BnBSpotTypes{
  id integer [primary key]
  spotId integer
  BnB boolean
  NatureLodge boolean 
  FarmStay boolean
}

Table PrivacyType {
  id integer [primary key]
  spotId integer
  Entire boolean
  PrivateRoom boolean
  SharedRoom boolean
}

Table FloorPlan{
  id integer [primary key]
  spotId integer
  Guests integer
  Beds integer
  Bedrooms integer
  Bathrooms integer 
}

Table Amenities{
  id integer [primary key]
  spotId integer
  Pool boolean
  Patio boolean
  FirePit boolean
  FirePlace boolean
  ExerciseEquipment boolean
  Wifi boolean
  TV boolean
  Kitchen boolean
  Washer boolean
  AirConditioning boolean
  SmokeAlarm boolean
  FirstAidKit boolean
  FireExtinguisher boolean
}

Table Photos{
  id integer [primary key]
  spotId integer
  photoArray array
}
// Ref: Businesses.ownerId > Users.id
// Ref: Reviews.userId > Users.id
// Ref: Businesses.amenitiesId - Amenities.id

// // Ref: "GroupOfCollections"."userId" - "Users"."id"

// Ref: Reviews.businessId > Businesses.id

// Ref: Businesses.businessTypeId > BusinessTypes.id



// Ref: "BusinessTypes"."id" < "BusinessTypes"."name"





Ref: "ApartmentSpotTypes"."spotId" - "Spots"."id"

Ref: "HouseSpotTypes"."spotId" - "Spots"."id"

Ref: "SecondarySpotTypes"."spotId" - "Spots"."id"

Ref: "BnBSpotTypes"."spotId" - "Spots"."id"



Ref: "SpotTypes"."spotId" - "Spots"."id"

Ref: "PrivacyType"."spotId" - "Spots"."id"


Ref: "FloorPlan"."spotId" - "Spots"."id"

Ref: "Amenities"."spotId" - "Spots"."id"

Ref: "Photos"."spotId" - "Spots"."id"

Ref: "Spots"."userId" > "Users"."id"
```