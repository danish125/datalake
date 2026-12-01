{ printf 'RULE\tDESCRIPTION\tSERVICE_TYPE\tCOUNT\n'
for r in $(aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT --query 'ComplianceByConfigRules[].ConfigRuleName' --output text); do
  d=$(aws configservice describe-config-rules --config-rule-names "$r" --output json | jq -r '.ConfigRules[0].Description // "-" | gsub("[\\n\\t]";" ") | .[0:60] | if . == "" then "-" else . end')
  aws configservice get-compliance-details-by-config-rule --config-rule-name "$r" --compliance-types NON_COMPLIANT --output json |
  jq -r --arg r "$r" --arg d "$d" '.EvaluationResults | [$r, $d, ([.[].EvaluationResultIdentifier.EvaluationResultQualifier.ResourceType] | unique | join(",")), length] | @tsv'
done; } > rules.tsv
awk -F'\t' '{printf "%-50.50s | %-60s | %-35s | %s\n",$1,$2,$3,$4}' rules.tsv





{ echo '"RULE","DESCRIPTION","SERVICE_TYPE","COUNT"'
for r in $(aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT --query 'ComplianceByConfigRules[].ConfigRuleName' --output text); do
  d=$(aws configservice describe-config-rules --config-rule-names "$r" --output json | jq -r '.ConfigRules[0].Description // "-" | gsub("[\\r\\n\\t]";" ") | if . == "" then "-" else . end')
  aws configservice get-compliance-details-by-config-rule --config-rule-name "$r" --compliance-types NON_COMPLIANT --output json |
  jq -r --arg r "$r" --arg d "$d" '.EvaluationResults | [$r, $d, ([.[].EvaluationResultIdentifier.EvaluationResultQualifier.ResourceType] | unique | join(",")), length] | @csv'
done; } > rules.csv; wc -l rules.csv




  { echo '"RULE","DESCRIPTION","SERVICE_TYPE","COUNT","RESOURCES"'
for r in $(aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT --query 'ComplianceByConfigRules[].ConfigRuleName' --output text); do
  d=$(aws configservice describe-config-rules --config-rule-names "$r" --output json | jq -r '.ConfigRules[0].Description // "-" | gsub("[\\r\\n\\t]";" ") | if . == "" then "-" else . end')
  aws configservice get-compliance-details-by-config-rule --config-rule-name "$r" --compliance-types NON_COMPLIANT --output json |
  jq -r --arg r "$r" --arg d "$d" '.EvaluationResults | [$r, $d, ([.[].EvaluationResultIdentifier.EvaluationResultQualifier.ResourceType] | unique | join(",")), length, ([.[].EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId] | join(", "))] | @csv'
done; } > rules_resources.csv; wc -l rules_resources.csv
