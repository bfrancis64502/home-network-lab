# Home Lab Notes

## Objective
Create a physically isolated network lab environment to support experimentation without impacting a production home network used for work-from-home activities.

---

## Current State

- Dedicated router and switch configured
- Separate LAN established (10.0.0.1)
- Devices connected and communicating across network
- Raspberry Pi integrated as Linux-based endpoint

---

## Key Decisions

- Implemented physical isolation instead of sharing existing network
- Designed lab to support future segmentation and security controls
- Prioritized stability of primary network over convenience

---

## Challenges

- Initial connectivity issues when accessing router interface
- Understanding correct gateway and IP configurations
- Ensuring devices communicate correctly across switch

---

## Lessons Learned

- Network isolation is critical in real-world environments
- IP addressing and gateway configuration are foundational
- Troubleshooting builds deeper understanding than initial setup
- Infrastructure should be designed with future expansion in mind

---

## Next Steps

- Implement VLAN-based segmentation
- Deploy Docker on Raspberry Pi
- Introduce monitoring and logging capabilities
- Begin integration with Azure cloud environment