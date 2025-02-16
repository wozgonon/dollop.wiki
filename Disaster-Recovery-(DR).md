RTO is about Down Time while RPO is about acceptable Data Loss.

```
RTO = time of failure - time of backup (how much down time)
RPO = time of recovery - time of failure (much much data will be lost)
```

> recovery time objective (RTO) is the targeted duration of time between the event of failure and the point where operations resume. A recovery point objective (RPO) is the maximum length of time permitted that data can be restored from, which may or may not mean data loss.

### Disaster Recovery Methods

- Multi-site Active-Active - complete copy -  RPO=0,  RTO=0
- Backup restore   - bare minimum Disaster Recovery  
- Pilot light: a minimal version of an environment is always running (analogy with gas heater)
- Warm standby:  RPO=0,  RTO= ... n > 0 ...  , scaled down version , extends pilot light 

## CloudEndure for Disaster Recovery

Sub-second Recovery Point Objectives (RPOs). Recovery Time Objectives (RTOs) of minutes

