Architecture Overview

This document provides a brief overview of the Media Player’s architecture and the design patterns used to achieve flexibility, modularity, and extensibility.

The application is a simple yet adaptable media player capable of playing content from various sources.
Its architecture leverages multiple structural design patterns to ensure that new features or playback mechanisms can be added with minimal changes to existing code.

Design Patterns Used
    •Bridge Pattern
    The MediaPlayer and RenderImpl components form a Bridge pattern.
    This design decouples the media player from the rendering implementation, allowing runtime switching between different rendering strategies such as SoftwareRenderImpl and HardwareRenderImpl.

    •Decorator Pattern
    The PlayerDecorator class and its subclasses—SubtitlePlugin, EqualizerPlugin, and WatermarkPlugin—use the Decorator pattern to dynamically add features to the MediaPlayer at runtime without modifying its core logic.

    •Adapter Pattern
    The MediaSource interface, along with its implementations (LocalFileSource, HlsStreamSource, RemoteApiSource), applies the Adapter pattern.
    This provides a consistent interface for accessing different media sources, simplifying integration of new or external data providers.

    •Proxy Pattern
    The CachingProxy acts as a Proxy around a MediaSource, adding transparent caching to improve performance and reduce redundant data fetching from remote locations.

    •Composite Pattern
    The Playlist class follows the Composite pattern, allowing it to hold a collection of Playable objects—either individual MediaItems or nested Playlists.
    This enables uniform handling of single tracks and grouped collections.

