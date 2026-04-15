# location_max_platform_interface

A common platform interface for the [`location_max`][location] plugin.

This interface allows platform-specific implementations of the `location_max`
plugin, as well as the plugin itself, to ensure they are supporting the same
interface.

# 技术支持邮箱(1539841933@qq.com)。

# Usage

To implement a new platform-specific implementation of `location_max`, extend
[`LocationPlatform`][LocationPlatform] with an implementation that performs the
platform-specific behavior, and when you register your plugin, set the default
`LocationPlatform` by calling `LocationPlatform.instance = MyLocation()`.

# Note on breaking changes

Strongly prefer non-breaking changes (such as adding a method to the interface)
over breaking changes for this package.

See https://flutter.dev/go/platform-interface-breaking-changes for a discussion
on why a less-clean interface is preferable to a breaking change.

[location]: https://pub.dev/packages/location_max
[LocationPlatform]: ./lib/location_max_platform_interface.dart
