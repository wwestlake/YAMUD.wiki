``` JSON

[
  {
    "Id": "2c6847c8-dc48-471e-b56c-2d68026bc5f4",
    "Owner": "f34aa2a5-d0b5-4f01-8ae3-0b0fa1bf58f7",
    "Name": "Crimson Hall",
    "Description": "The grand hall is lined with ancient banners, flickering torches casting eerie shadows.",
    "Address": "1,1,0",
    "Exits": [
      {
        "Id": "b41c17d9-8334-4aa7-af61-5f5c9a6e4022",
        "Direction": "North",
        "Name": "To the Amber Chamber",
        "Description": "A sturdy oak door leading north.",
        "ToRoom": "376243f7-f117-4df9-8756-6479b6a5e123"
      }
    ],
    "Items": [
      {
        "Id": "b7a019c8-d486-48e3-8e7c-f6b7bc422f3e",
        "Name": "Bronze Candlestick",
        "Description": "An old, ornate candlestick, covered in verdigris.",
        "CreatedAt": "2024-04-15T00:00:00Z",
        "LastModifiedAt": "2024-04-29T00:00:00Z",
        "WearAndTear": 300,
        "Weight": 1200
      }
    ]
  },
  {
    "Id": "376243f7-f117-4df9-8756-6479b6a5e123",
    "Owner": "bf35e497-afe1-47de-a8f4-1dd533f4a167",
    "Name": "Amber Chamber",
    "Description": "This smaller room glows with a warm light from the amber wall inlays.",
    "Address": "2,1,0",
    "Exits": [
      {
        "Id": "d4509367-721b-4d89-89f6-4d6b60a7187b",
        "Direction": "South",
        "Name": "Back to Crimson Hall",
        "Description": "A simple passage leading back to the grand hall.",
        "ToRoom": "2c6847c8-dc48-471e-b56c-2d68026bc5f4"
      },
      {
        "Id": "8d9b07b5-9f39-4500-941b-37d6ecc0b60e",
        "Direction": "East",
        "Name": "To the Sapphire Gallery",
        "Description": "An archway draped with silk curtains leading east.",
        "ToRoom": "0345f636-5f05-4f6e-a5c6-1c5e5e08b2fd"
      }
    ],
    "Items": []
  },
  {
    "Id": "0345f636-5f05-4f6e-a5c6-1c5e5e08b2fd",
    "Owner": "ad3467f4-d0f6-4b9a-8d3c-28fb0d375a6f",
    "Name": "Sapphire Gallery",
    "Description": "The long gallery features sapphire-encrusted walls and a high arched ceiling.",
    "Address": "2,2,0",
    "Exits": [
      {
        "Id": "f0369bf3-3a5d-4f50-bbff-ff4b5c71d492",
        "Direction": "West",
        "Name": "Back to Amber Chamber",
        "Description": "A decorated corridor leading back to the warm amber chamber.",
        "ToRoom": "376243f7-f117-4df9-8756-6479b6a5e123"
      }
    ],
    "Items": []
  }
]


```