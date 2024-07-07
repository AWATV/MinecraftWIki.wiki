# Tests

## 1.21

![Minecraft servers list 1.21](https://github.com/AWATV/MinecraftWIki/assets/111561766/fa666fb8-bfd2-4858-8e33-8922a6dc400c)

# Results

When sending the `0xFE` byte to a Minecraft server, we expect a response containing server data. This data typically includes:

- Server protocol version
- Server Message of the Day (MOTD)
- Current player count
- Maximum player limit

## V1 (Versions Below 1.7)

For Minecraft server versions below 1.7, the server response data should be split based on the **windows** at the start and end of the response.

## V2 (Versions 1.7 and Above)

For Minecraft server versions 1.7 and above, the server response data should be split by **NUL** (null) bytes.