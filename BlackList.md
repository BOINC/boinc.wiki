# Blacklisting hosts

To blacklist a host, set its `max_results_day` field to -1. This will cause all of its scheduler requests to return an error message and do nothing else (no jobs or trickle messages will be sent or received).
