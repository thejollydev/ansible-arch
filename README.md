# ansible-arch — moved

This repository is archived. Its playbook, roles and full history moved into
[bezaforge-infrastructure](https://github.com/thejollydev/bezaforge-infrastructure)
on 2026-11-29, where the laptop is configured with the servers from one
inventory:

```bash
ansible-playbook ansible/site.yml --limit laptop --ask-become-pass --ask-vault-pass
```

See `docs/laptop.md` there. Nothing here is maintained.
