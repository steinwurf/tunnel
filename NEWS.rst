News for tunnel
===============

This file lists the major changes between versions. For a more detailed list of
every change, see the Git log.

Latest
------
* tbd

22.0.0
------
* Major: Update poke to version 18, which uses verify version 7.
* Minor: Remove the GCC Oldest and Clang Oldest CI builds.

21.0.1
------
* Patch: Fix CMake configure failing with duplicate ``CLI11`` targets when a
  dependency (poke 17.3.0) has already added CLI11.
* Patch: Update locked dependency versions.
* Patch: On macOS the utun unit is now chosen by the kernel. Previously
  ``interface::create()`` always requested ``utun6`` and failed if it was
  already in use, so only one interface could exist per machine.
* Patch: On macOS failures now report the actual system error instead of
  ``io_error``, and an invalid address string reports ``invalid_argument``.
* Patch: On macOS ``ipv4()``, ``ipv4_netmask()``, ``mtu()`` and ``is_up()``
  now report errors instead of silently returning empty values.

21.0.0
------
* Major: A tun interface created with ``vnet_hdr`` now only enables checksum
  offload (``TUN_F_CSUM``) instead of ``TUN_F_CSUM | TUN_F_TSO4 | TUN_F_UFO``.
  Segmentation offloads can be enabled with ``interface::set_offload()``.
  Checksum offload is always kept enabled so that applications using
  ``UDP_SEGMENT`` over the interface work on Linux before 6.11, where sends
  otherwise fail with ``EIO``.
* Minor: Added ``interface::set_offload()`` for enabling TCP/UDP
  segmentation offload on tun interfaces created with ``vnet_hdr``.

20.0.0
------
* Major: bumped Poke v17

19.0.1
------
* Patch: Removed pedantic error flag when building
* Patch: Updated waf such that the unit tests are running correctly
* Patch: Added cleanup after protobuf in tests

19.0.0
------
* Major: Only use cmake to build
* Major: bumped Platform v6
* Major: bumped Poke v16
* Major: bumped Asio v4
* Major: bumped gtest v6

18.1.0
------
* Minor: Prefix actions.

18.0.0
------
* Major: Update poke to version 15.

17.0.0
------
* Major: Update poke to version 14.

16.0.0
------
* Major: Merged the tun_interface and tap_interface classes into a single
  class called interface. The interface class can now create both TUN and TAP
  interfaces based on the interface_type parameter provided to the create methods
  config argument.

15.0.0
------
* Minor: Add initial macos/Darwin support.
* Major: Change interface from seperate args to a struct

14.1.1
------
* Patch: Only have CLI11 as a dependency if compilation is toplevel

14.1.0
------
* Minor: Add tap support and proper in repository testing

14.0.0
------
* Major: Updated poke to version 13.

13.1.0
------
* Minor: Added documentation for all functions in the ``tun_interface`` class.
* Minor: Changed backend parameter order to always have the error code last.
* Patch: Removed duplicated code.

13.0.0
------
* Major: Updated poke to use version 12.

12.0.0
------
* Major: Updated poke to use version 11.

11.0.0
------
* Minor: Updated poke to use version 10.
* Major: Extended the log_callback to now also take a std::any user data argument.

10.0.2
------
* Patch: Upgraded poke to use 9.
* Patch: Upgraded abacus to use 6.

10.0.1
------
* Patch: Upgraded poke to use 8.0.0.

10.0.0
------
* Major: Update dependencies to use Poke 7.

9.0.1
-----
* Patch: Fixed a bug where insufficient permissions would cause the library to
  assert instead of throwing an exception when using the exception-based API.

9.0.0
-----
* Major: Use waf-tools 5.

8.1.0
-----
* Minor: Support for TSO and UFO on Linux.

8.0.0
-----
* Major: Upgrade to poke version 5.
* Major: Change structure so that details are now under ``detail`` namespace.

7.0.0
-----
* Major: Added a dependency on `poke`
* Minor: Added an empty Windows and Mac implementation of tun_interface.
  Will throw errors if used.

6.0.2
-----
* Patch: Renamed namespace `linux` to `platform_linux` to avoid conflicts with
  `linux` define set by gcc and clang.

6.0.1
------
* Patch: Removed check for OpenWRT as the library seems to compile with OpenWRT 21.02.0
* Patch: Removed an unnecessary header include causing redefinition of struct ethhdr

6.0.0
-----
* Major: Do not prepend a protocol information header, i.e.,
  add the IFF_NO_PI flag.

5.1.0
-----
* Minor: Added CMake support.
* Minor: Updated waf.

5.0.0
-----
* Major: Upgrade platform dependency.

4.1.1
-----
* Patch: Disable OpenWRT platform.

4.1.0
-----
* Minor: Upgrade to boost 4

4.0.0
-----
* Major: Refactor project with an all new API.
* Major: Removed external boost dependency.
* Major: Added platform dependency.

3.0.0
-----
* Major: Wanted device name must now be less than ``IFNAMSIZ-1``.
* Minor: Added ``ipv4`` and ``is_default_route_enabled``.
* Major: Renamed ``set_default_route`` -> ``enable_default_route`` and
  ``remove_default_route`` -> ``disable_default_route``.

2.0.0
-----
* Major: Removed a couple of abbreviations.
* Major: Changed API to take pointer and size instead of std::vector.
* Patch: Fixed make_tun_interface so that it now takes a const string reference
  to the dev name.
* Major: Removed dependency on Links.
* Minor: Added uint32_t mtu() const.

1.1.0
-----
* Minor: Added set_mtu on tun_interface

1.0.1
------
* Patch: waf now only builds project for linux platforms

1.0.0
-----
* Major: Added tun_interface class
* Major: Added nanonet scripts for quick testing
* Minor: Added tunnel example
