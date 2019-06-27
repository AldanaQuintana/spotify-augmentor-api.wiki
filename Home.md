## INFO

**The time of the api is on UTC**

## Usage

- Top 10 at current time

```bash
curl -X GET 'http://spotify-augmentor.danacodes.tech/top-10'
```

- Top 10 of a specific moment. 

Use the parameter *at*. The time should have the following format: **YYYY-MM-DDTHH:mm:ss**

```bash
curl -X GET 'http://spotify-augmentor.danacodes.tech/top-10?at=2019-06-26T01:20:00'
```

## Response example

```json
{
   "top_10":{
      "from":"2019-06-27 01:21:43 UTC",
      "to":"2019-06-27 01:31:43 UTC",
      "tracks":[
         {
            "id":"27wbXcZKmqNV85Iz0SIJpI",
            "play_count":2,
            "name":"Highway Tune",
            "artist":"Greta Van Fleet"
         },
         {
            "id":"1Qdnvn4XlmZANCVy3XjrQo",
            "play_count":2,
            "name":"Show Me How to Live",
            "artist":"Audioslave"
         },
         {
            "id":"3RJeEv9n8dP55yeHucEMxB",
            "play_count":2,
            "name":"Black Hole Sun",
            "artist":"Scott Bradlee's Postmodern Jukebox"
         },
         {
            "id":"0bVtevEgtDIeRjCJbK3Lmv",
            "play_count":1,
            "name":"Welcome To The Jungle",
            "artist":"Guns N' Roses"
         },
         {
            "id":"15e7BGo5XAH2gnEFaw5XAe",
            "play_count":1,
            "name":"Meet On The Ledge",
            "artist":"Greta Van Fleet"
         },
         {
            "id":"51ChrwmUPDJvedPQnIU8Ls",
            "play_count":1,
            "name":"Dive",
            "artist":"Ed Sheeran"
         },
         {
            "id":"0YammaEkYSeo9vQYZ1OwS6",
            "play_count":1,
            "name":"Say My Name",
            "artist":"David Guetta"
         },
         {
            "id":"2Cd9iWfcOpGDHLz6tVA3G4",
            "play_count":1,
            "name":"Waka Waka (This Time for Africa) [The Official 2010 FIFA World Cup (TM) Song]",
            "artist":"Shakira"
         },
         {
            "id":"3ZFTkvIE7kyPt6Nu3PEa7V",
            "play_count":1,
            "name":"Hips Don't Lie",
            "artist":"Shakira"
         },
         {
            "id":"0ofbQMrRDsUaVKq2mGLEAb",
            "play_count":1,
            "name":"Havana",
            "artist":"Camila Cabello"
         }
      ]
   }
}
```