index=* sourcetype=linux_secure

index=* "Failed password"

index=* "Failed password" | stats count

index=* "Failed password" | stats count | where count > 5