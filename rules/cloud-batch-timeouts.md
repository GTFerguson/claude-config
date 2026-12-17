# Cloud batch job timeouts and receipts

- Give batch jobs generous wall-clock headroom. Start at roughly twice the measured
  comparable duration, including setup, downloads, all trials, and result upload.
  Allow more for uncertain work. A timeout is a backstop for a stuck job.
- Stay within the user's approved spend and any real service limit. If the full
  workload cannot fit with headroom, split it into independently useful runs.
  Check completed receipts before retrying and resume only the missing work.
- Persist each completed trial or shard as soon as it finishes. Write results to
  a uniquely named durable object before starting more compute. Log the summary
  and object reference so a later timeout cannot hide successful work.
