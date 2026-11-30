# Lab build checklist

- [ ] check virtualization is on (task manager > performance > cpu, "Virtualization: Enabled")
- [ ] install VirtualBox
- [ ] download the windows evaluation iso and the ubuntu server iso
- [ ] create the windows VM (2 cores, 4GB ram, 60GB disk)
- [ ] create the ubuntu VM (2 cores, 2GB ram, 25GB disk)
- [ ] put both on an internal network adapter
- [ ] snapshot both while clean ("fresh install")
- [ ] give the windows VM a static IP, ping it from the linux one
- [ ] snapshot again ("network working")
- [ ] run updates on both
- [ ] start breaking things on purpose
