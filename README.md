# ShopCalc 64

CSC418 | FA23-BSE-064

Run `mvn clean test package` and `docker build -t shopcalc-64:local .` on a JDK 17+ host.
Run `docker run --rm --name shopcalc-64 -p 8064:8080 -e REG_NO=FA23-BSE-064 shopcalc-64:local`
on a free port. The Jenkins job owns this port on the lab host.

| Request | Expected |
| --- | --- |
| /score?x=5 | 27 |
| /score?x=-5 | -3 |
| /score or /score?x=bad | HTTP 400 |

GitHub Actions builds for amd64 and arm64. Jenkins polls main and tags local images with its build number.
Approve only a tested revision. Check both smoke results after deployment.

On the Amazon Linux lab host run `ansible-playbook monitoring/site.yml` twice.
The second run should have zero changes. Check /targets and /alerts on port 9090.
The exporter listens only on loopback. AppDown and HighCPU each require a minute.
