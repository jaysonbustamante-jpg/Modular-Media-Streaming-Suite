Design Rationale

This document outlines the design rationale for the Media Player, focusing on the design patterns that enable flexibility, scalability, and maintainability.

Bridge Pattern
The Bridge Pattern is used to decouple the MediaPlayer from its rendering implementation (RenderImpl).
•	Abstraction: MediaPlayer
•	Implementor: RenderImpl
This design allows the rendering implementation to change independently of the media player logic.
For example, the system can switch between SoftwareRenderImpl and HardwareRenderImpl at runtime without modifying MediaPlayer’s code.
This flexibility supports multiple platforms and varying performance or quality requirements.

Decorator Pattern
The Decorator Pattern enables the addition of features to the MediaPlayer dynamically at runtime.
•	Component: MediaPlayer
•	Decorator: PlayerDecorator
•	Concrete Decorators: SubtitlePlugin, EqualizerPlugin, WatermarkPlugin
Decorators wrap the core player, adding new behaviors before or after delegating to the wrapped instance.
This allows optional features like subtitles, equalizers, and watermarks to be added without modifying existing code, promoting modularity and open-ended extensibility.

Adapter Pattern
The Adapter Pattern provides a consistent interface for accessing different types of media sources.
•	Target: MediaSource
•	Adaptees: LocalFileSource, HlsStreamSource, RemoteApiSource
Each adapter encapsulates the unique behavior of a media source and exposes a unified open() method that returns a Stream.
This makes it easy for MediaItem objects to work with diverse sources and simplifies the integration of new data providers in the future.

Proxy Pattern
The Proxy Pattern is implemented to introduce caching functionality for remote media sources.
•	Subject: MediaSource
•	Proxy: CachingProxy
The CachingProxy wraps a real MediaSource, intercepting the open() call to check for a cached stream before fetching from the source.
If a cache hit occurs, it serves the local copy; otherwise, it retrieves, caches, and returns the stream.
This improves performance and reduces redundant data fetching from external servers.

Composite Pattern
The Composite Pattern allows both single MediaItems and collections of them (Playlists) to be handled uniformly.
•	Component: Playable
•	Leaf: MediaItem
•	Composite: Playlist
Both MediaItem and Playlist implement the Playable interface.
A Playlist can contain both individual tracks and nested playlists, forming a hierarchical structure.
When playWith() is invoked on a Playlist, it iterates through all its child elements, calling playWith() on each — allowing entire playlists to be played with a single command.

