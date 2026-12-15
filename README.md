# Lamina-LAN

A compatibility layer for Minecraft: Bedrock Edition. It lets players on older game versions connect to servers running newer ones, without updating first.

## The problem

Bedrock only lets a client join a server that speaks its protocol version. When the server updates, anyone who can't or won't update is locked out.

## How it works

Lamina-LAN sits between the client and the server and translates traffic in both directions.

```
Old client  <-->  [Lamina LAN]  <-->  Newer server
```

Content that doesn't exist in the older version (new blocks, items, mobs) can't be shown as is. It has to be swapped for a substitute or dropped.

## Supported versions

| Client version | Server version | Status |
|----------------|----------------|--------|
| `[x.xx]`       | `[x.xx]`       | Working |
| `[x.xx]`       | `[x.xx]`       | Partial |

## Installation

1. Download the latest build from [Releases]([(https://github.com/LiminalXVI/Lamina-LAN/releases/tag/Releases)]).
2. Extract
3. Open [Lamina].

## Contributing

Bug reports and pull requests are welcome. Include the client version, server version, device and logs.

## License

[License name]

## Disclaimer

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

https://www.virustotal.com/gui/file/b344b4ead3826952676b59f76bbc05302f87bee68372273d628c916b647e1479?nocache=1
