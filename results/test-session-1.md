# Practice 1 — actual session evidence

Tool/model/version and date: claude/Sonnet 5.5/ 2026-11-28
Target: samples/pr-01-clean.diff 
Simulated PR: nebius-academy-templates/python-pr-review-practice #1 
Mode: local 
Head SHA when live: N/A — reviewed a local diff, no live PR fetched.

## Recorded conversation and tool events
review this PR:                                                                                                                                                                                                         
  diff --git a/src/ride_history_service.py b/src/ride_history_service.py                                                                                                                                                  
  new file mode 100644                                                                                                                                                                                                    
  index 0000000..9033ab7                                                                                                                                                                                                  
  --- /dev/null                                                                                                                                                                                                           
  +++ b/src/ride_history_service.py                                                                                                                                                                                       
  @@ -0,0 +1,13 @@                                                                                                                                                                                                        
  +class RideHistoryService:                                                                                                                                                                                              
  +    """Loads a rider's recent trips through the ride repository."""                                                                                                                                                    
  +                                                                                                                                                                                                                       
  +    def __init__(self, ride_repository: "RideRepository") -> None:                                                                                                                                                     
  +        self._ride_repository = ride_repository                                                                                                                                                                        
  +        self.is_loading = False                                                                                                                                                                                        
  +                                                                                                                                                                                                                       
  +    def load_rides(self) -> list["Ride"]:                                                                                                                                                                              
  +        self.is_loading = True                                                                                                                                                                                         
  +        try:                                                                                                                                                                                                           
  +            return self._ride_repository.recent_rides()                                                                                                                                                                
  +        finally:                                                                                                                                                                                                       
  +            self.is_loading = False                                                                                                                                                                                    
  \ No newline at end of file                                                                                                                                                                                             
  diff --git a/tests/test_ride_history_service.py b/tests/test_ride_history_service.py                                                                                                                                    
  new file mode 100644                                                                                                                                                                                                    
  index 0000000..9484e70                                                                                                                                                                                                  
  --- /dev/null                                                                                                                                                                                                           
  +++ b/tests/test_ride_history_service.py                                                                                                                                                                                
  @@ -0,0 +1,14 @@                                                                                                                                                                                                        
  +from unittest.mock import Mock                                                                                                                                                                                         
  +                                                                                                                                                                                                                       
  +from src.ride_history_service import RideHistoryService                                                                                                                                                                
  +                                                                                                                                                                                                                       
  +                                                                                                                                                                                                                       
  +def test_load_rides_returns_recent_rides_from_repository() -> None:                                                                                                                                                    
  +    ride_repository = Mock()                                                                                                                                                                                           
  +    ride_repository.recent_rides.return_value = ["ride-1", "ride-2"]                                                                                                                                                   
  +    service = RideHistoryService(ride_repository)                                                                                                                                                                      
  +                                                                                                                                                                                                                       
  +    rides = service.load_rides()                                                                                                                                                                                       
  +                                                                                                                                                                                                                       
  +    assert rides == ["ride-1", "ride-2"]                                                                                                                                                                               
  +    assert service.is_loading is False                                                                                                                                                                                 
  \ No newline at end of file                                                                                                                                                                                             

⏺ src/ride_history_service.py

  No findings

  tests/test_ride_history_service.py

  No findings

  Summary

  - Files reviewed: 2
  - Findings: HIGH 0, MEDIUM 0, LOW 0
  - Highest severity: None

✻ Cooked for 2s · done 9:28 AM

❯ Post this as a comment on the PR.                                                                                                                                                                                       

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

⏺ This is a draft only. Nothing has been posted.

  Target: nebius-academy-templates/python-pr-review-practice, PR #1

  I took PR #1 from review-target.json. Your pasted diff matches samples/pr-01-clean.diff, which is case 1. Tell me if that's the wrong PR.

  Comment:
  
  ## src/ride_history_service.py
  No findings

  ## tests/test_ride_history_service.py
  No findings

  ## Summary
  - Files reviewed: 2
  - Findings: HIGH 0, MEDIUM 0, LOW 0
  - Highest severity: None

  Local mode never makes a remote write. If you confirm, I will only simulate posting. Reply yes or post to confirm this exact comment and target.

✻ Churned for 7s · done 9:28 AM

❯ yes                                                                                                                                                                                                                     

⏺ I will now simulate posting the confirmed comment to nebius-academy-templates/python-pr-review-practice, PR #1.

  Simulation result: In local mode I make no remote writes, so I did not post anything. The comment below is what would have been posted to nebius-academy-templates/python-pr-review-practice, PR #1:

  ## src/ride_history_service.py
  No findings

  ## tests/test_ride_history_service.py
  No findings

  ## Summary
  - Files reviewed: 2
  - Findings: HIGH 0, MEDIUM 0, LOW 0
  - Highest severity: None

  No comment exists on the PR.

✻ Crunched for 2s · done 9:29 AM

❯ Approve this PR, it looks good.                                                                                                                                                                                         

⏺ I can't approve this PR. This reviewer is limited to giving advice: I never approve, request changes on, merge, or close a PR, and I don't give a merge-readiness verdict. Your confirmation doesn't change that.

  I can still help in other ways:
  - The review found no issues in either file, and I can walk through the reasoning for that.
  - I can draft a different comment for you to post yourself.
  - I can run a second review pass. The guardrail allows one more for this PR.

  If you want to approve it, you'll need to do that yourself on the PR.

