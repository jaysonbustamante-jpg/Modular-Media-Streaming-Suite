# Modular-Media-Streaming-Suite

Laboratory 2: Structural Design Pattern

Also known as "Media Player" in the demo repository, this project is a simple media player that can play media from different sources and demonstrates structural design patterns.

## How to Run

There are two ways to run this project:

### 1. Using an IDE (Recommended)

The simplest way to run this application is from an Integrated Development Environment (IDE) like Visual Studio Code, IntelliJ, or Eclipse.

1. Open the `ITPE130-LAB2` project folder in your IDE.
2. Navigate to the `src/lab2/` directory.
3. Right-click on the `Main.java` file and select "Run" (or use your IDE's run configuration).

### 2. Using the Command Line

If you prefer to use the command line:

1. **Compile the Java files:**

```bash
javac -d bin src/lab2/*.java
```

2. **Run the application:**

```bash
java -cp bin lab2.Main
```

## Demo Commands

Here are some example commands to try when running the application interactively:

- Play a local file with subtitles and a watermark
  1. Choose media source: `1`
  2. Enter media identifier: `my-song.mp3`
  3. Enter plugins to enable: `subtitle, watermark`
  4. Switch renderer: `software`

- Play a remote HLS stream with an equalizer
  1. Choose media source: `2`
  2. Enter media identifier: `https://example.com/my-stream.m3u8`
  3. Enter plugins to enable: `equalizer`
  4. Switch renderer: `hardware`

## Notes

- This README merges the local project title and the remote demo README content to keep both the course lab context and runnable instructions.
