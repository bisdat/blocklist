# Pi-hole policy

Edit custom filters here through a pull request. Pi-hole subscribes to
the raw files on main. After merging, refresh Gravity on both resolvers
and check that the expected entries loaded. A list contents change
alone does not change the subscription settings.

| File | Type | Groups |
| --- | --- | --- |
| pihole_block.txt | Block | Default and IoT |
| pihole_whitelist.txt | Allow | Default and IoT |
| pihole_home_block.txt | Block | Default |
| pihole_home_whitelist.txt | Allow | Default |

Before adding a rule, check the enabled subscriptions for the same
group, action and coverage. An exact block does not cover subdomains.
An allow exception can intentionally override a blocked name.

Use one hostname per line for exact matches. Use `||example.com^`
on a blocklist or `@@||example.com^` on an allowlist for the domain
and all subdomains. DNS filters cannot match URL paths.
