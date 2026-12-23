# Multiple Spanning Tree Protocol (MST / 802.1s) Lab

GNS3 switching lab implementing MST regions to map multiple VLANs into a reduced number of spanning-tree instances for efficient Layer 2 loop prevention and load balancing.

## Key Concepts
- MST region configuration (region name, revision number, and VLAN-to-instance mapping)
- Root bridge selection and path-cost tuning per instance
- Reduced CPU/memory overhead compared to per-VLAN spanning tree (PVST+)
