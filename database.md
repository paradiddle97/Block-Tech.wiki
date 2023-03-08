# Database Structure

Write about you modelled your database.

* What data types are you using based on your input fields?
* How did you structure your database (datamodel)?
* What does the document structure look like in MongoDB?
* Did you use multiple collections?

It can be helpful to visualize the database with diagrams or screenshots of your cluster.

<!-- code uit server.js die ik niet meer gebruik:
// als je dit niet gebruitk kan het weg

// // datavase gedeelte

// data opvragen uit mapsplore database
// async function maps () {
//   try {
//     await client.connect()
//     console.log('Connected correctly to server')

//     const db = client.db('mapsplore')
//     const coll = db.collection('maps')
//     const cursor = coll.find()

//     await cursor.forEach(console.log)
//   } finally {
//     // Ensures that the client will close when you finish/error
//     await client.close()
//   }
// }

// maps().catch(console.dir)

// All Maps array
// const maps = [{
//   name: 'waterVillage',
//   url: '../images/waterVillage.png',
//   year: 'future',
//   season: 'summer',
//   envoirement: 'sea',
//   size: 'small'
// },
// {
//   name: 'clayVillage',
//   url: '../images/clayVillage.png',
//   year: 'present',
//   season: 'summer',
//   envoirement: 'flat',
//   size: 'medium'
// },
// {
//   name: 'undergroundBase',
//   url: '../images/undergroundBase.png',
//   year: 'future',
//   season: 'fall',
//   envoirement: 'underground',
//   size: 'medium'
// },
// {
//   name: 'sandStorm',
//   url: '../images/sandStorm.png',
//   year: 'future',
//   season: 'fall',
//   envoirement: 'desert',
//   size: 'big'
// },
// {
//   name: 'rainForest',
//   url: '../images/rainForest.png',
//   year: 'past',
//   season: 'summer',
//   envoirement: 'forest',
//   size: 'medium'
// },
// {
//   name: 'desertVillage',
//   url: '../images/desertVillage.png',
//   year: 'past',
//   season: 'summer',
//   envoirement: 'desert',
//   size: 'small'
// },
// {
//   name: 'futureScape',
//   url: '../images/futureScape.png',
//   year: 'future',
//   season: 'spring',
//   envoirement: 'desert',
//   size: 'big'
// },
// {
//   name: 'snowLabs',
//   url: '../images/snowLabs.png',
//   year: 'future',
//   season: 'winter',
//   envoirement: 'mountains',
//   size: 'big'
// }] -->