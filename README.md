# MCPing

A lightweight, robust Java library for pinging Minecraft servers. Retrieve server status, player counts, MOTD, and version information with support for both modern and legacy server protocols.

## Features

- **Modern Ping Support:** Compatible with Minecraft 1.7+ Server List Ping protocol.
- **Legacy Ping Support:** Fallback support for older servers (1.6 and below).
- **Detailed Response:** Parses server version, current/max players, and MOTD (description).
- **Configurable:** Customizable timeout, protocol version, and target port.
- **Asynchronous-ready:** Designed to be used in synchronous contexts but easily wrapped for async operations.

## Dependencies

This project relies on the following libraries:
- **Lombok**: For boilerplate code reduction (Builder pattern, Value objects).
- **DSL-JSON**: For fast and efficient JSON deserialization of server responses.

## Usage

### Basic Example

```java
import org.krittaphato3.mcping.MCPinger;
import org.krittaphato3.mcping.PingOptions;
import org.krittaphato3.mcping.model.ServerResponse;

public class Example {
    public static void main(String[] args) {
        // Configure ping options
        PingOptions options = PingOptions.builder()
                .hostname("mc.example.com")
                .port(25565)
                .timeout(3000) // 3 seconds timeout
                .build();

        // Create pinger instance
        MCPinger pinger = MCPinger.builder()
                .pingOptions(options)
                .build();

        // Fetch data
        ServerResponse response = pinger.fetchData();

        if (response != null) {
            System.out.println("MOTD: " + response.getDescription());
            System.out.println("Online: " + response.getPlayers().getOnline() + "/" + response.getPlayers().getMax());
            System.out.println("Version: " + response.getVersion().getName());
        } else {
            System.out.println("Failed to reach server.");
        }
    }
}
```

### Protocol Handling

The `fetchData()` method automatically attempts a modern ping first. If that fails (e.g., exceptions occur), it attempts a legacy ping. If both fail, it returns `null`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
