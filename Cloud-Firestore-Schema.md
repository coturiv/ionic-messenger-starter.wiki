```
├── users
│   ├── u1
│   │   ├── displayName: string
│   │   ├── email: string
│   │   ├── photoURL: string
│   │   │
│   |   └── chatChannels
│   |       └── c1
|   |            ├── channelId: string
|   |            ├── joinedAt : firestore.timestamp
│   │   ```
|   
├── converstations
│   ├── c1  
│   |   ├── channelName: string
│   |   ├── channelType: number (0:group, 1:direct)
│   |   │   
│   |   ├── members
│   |   |    ├── u1
│   |   |    |   ├── userId: string
|   |   |    |    
|   |   |    
|   |   ├── messages
│   |        ├── m1
│   |            ├── from: string (userId)
|   |            ├── message: string
|   |            ├── timestamp: firstore.timestamp

```

