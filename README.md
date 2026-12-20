# Pi-hole policy

Edit custom filters here through a pull request. Both Home (Default)
and IoT subscribe to the same two raw files on main.

| File | Type |
| --- | --- |
| pihole_block.txt | Block |
| pihole_whitelist.txt | Allow |

Before adding a rule, check the enabled subscriptions for the same action
and coverage in both groups. An exact block does not cover subdomains.
An allow exception can intentionally override a blocked name.

Use one hostname per line for exact matches. Use `||example.com^`
on the blocklist or `@@||example.com^` on the allowlist for the domain
and all subdomains. DNS filters cannot match URL paths.

After merging, refresh Gravity on both resolvers and verify the entries
and group assignments. A content change alone does not trigger Nebula Sync.
