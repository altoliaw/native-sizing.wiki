
# Native-Sizing Project Tutorial

---

## Architecture & Data Flow

```mermaid
flowchart TD
	 A[Start: WindowsSizingMainCaller::start] --> B[Load Config (JSON)]
	 B --> C[Create PCAP Objects]
	 C --> D[Start Packet Capture Threads]
	 C --> E[Start File Writer Thread]
	 D --> F[Packet Handler]
	 F --> G[Update Statistics]
	 E --> H[Periodic File Output]
	 F --> H
	 A --> I[Signal Handler (Ctrl+C)]
	 I --> J[Graceful Shutdown]
```

---

## Quick Start

1. **Build the Project**
	- On Linux: `./processMake.sh`
	- On Windows: Use MSYS2/MinGW64, then run `./processMake.sh`  
Use `-r` flag to remove original build directory when building.

2. **Configure Interfaces and Ports**
	- Edit `Settings/.Json/SizingMain.json`:
	  ```json
	  {
		 "base": {
			"service": [
			  { "interface": "14", "port": "1521" }
			],
			"writingFileSecond": 10
		 }
	  }
	  ```
	- Set `interface` to your network adapter index, and `port` to the ports you want to monitor.

3. **Run the Program**
	- On Windows: Run as administrator (May need to open powershell as administrator).
	- On Linux: Run as root or with sudo.
	- Output files will be created in the `Outputs/` directory.

---

## Runtime Flow (Windows)

1. **Entry Point:**
	- `WindowsSizingMainCaller::start(int, char**)` initializes config, sets up signal handlers, and launches threads.

2. **Configuration:**
	- Loads interface/port info from JSON using `FileParsers::InitializedJsonFileParser`.

3. **Packet Capture:**
	- For each interface, creates a `PCAP::WindowsPCAP` object and starts a thread running `packetTask`.
	- Each thread calls `pcap->execute(packetHandler)`, which loops and invokes `packetHandler` for each packet.

4. **Packet Processing:**
	- `packetHandler` extracts protocol headers, determines direction (TX/RX), updates statistics, and detects SQL traffic.
	- Calls `executePacketInformationUpdate` to update counters.

5. **Statistics Output:**
	- A separate thread runs `packetFileTask`, which periodically writes statistics to a TSV file in `Outputs/`.
	- Uses a Windows timer to trigger `signalAlarmHandler` for each interval.

6. **Graceful Shutdown:**
	- Ctrl+C triggers `signalInterruptedHandler`, which stops all threads, cancels timers, and closes files.

---

## Key Components

- **Config Loader:** Parses `SizingMain.json` for interfaces and ports.
- **PCAP Layer:** Abstracts packet capture (WinDivert on Windows, libpcap on Linux).
- **Packet Handler:** Processes each packet, updates per-port and global statistics.
- **File Writer:** Periodically outputs stats to TSV files.
- **Signal Handling:** Ensures clean shutdown on user interrupt.

---

## Output Example

The output file (e.g., `Outputs/trafficMonitor_XXXXXXXX.tsv`) contains columns:

| UTC | Type | Interface | Port | Number(amount) | Size(bytes) | MaxSize(bytes) | SQL number in interval | SQL size in interval | Avg SQL/sec | Peak SQL/sec |
|-----|------|-----------|------|----------------|-------------|---------------|-----------------------|---------------------|-------------|--------------|

---

## Tips & Troubleshooting

- **Administrator Privileges:** Required on Windows for WinDivert.
- **Config Errors:** Ensure your interface and port numbers match your system.  
  (WinDivert cannot sniff promiscuously, so it currently cannot sniff packets not directed at it.)
- **Output Not Appearing:** Check permissions and that the `Outputs/` directory exists.

---

## Advanced: Data Flow Details

1. **start** → `config` (loads config)
2. **start** → `packetTask` (thread) → `execute` (loop) → `packetHandler` (per packet)
3. **packetHandler** → `executePacketInformationUpdate` (updates stats)
4. **start** → `packetFileTask` (thread) → `signalAlarmHandler` (periodic, writes stats)
5. **start** → `signalInterruptedHandler` (on Ctrl+C, stops everything)

---

## References

- See `readme.md` for build and environment details.
- See `Settings/.Json/SizingMain.json` for configuration format.
- See `Outputs/` for generated statistics.

---