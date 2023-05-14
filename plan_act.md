# Scrutineering pkg
Package that runs the scrutineering tests

## scrut_mission node
### Description
- Node sends predefined commands to car 
- After node sends messages its waits until car reaches desired state before sending another
- If car doesn't respond in predefined time period raise TimeoutError

### Inputs
- configuration from [test_params.yml](https://github.com/UOA-FSAE/autonomous/blob/35-feat-scrutineering-mission/src/plan_act/scrutineering/config/test_params.yaml)

### Outputs
- None