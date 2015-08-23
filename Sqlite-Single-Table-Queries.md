For PSMs

`SELECT modified_sequence FROM Result WHERE sequence="FGANAILGVSLAVCK";`



For Peptide Sequences

`SELECT sequence, count(DISTINCT modified_sequence) as variant_count, count(*) as psm_count FROM ( SELECT * FROM Result  ) GROUP BY sequence ORDER BY psm_count DESC;`


For Variants

`SELECT modified_sequence, count(*) as psm_count FROM ( SELECT * FROM Result WHERE modified_sequence="FGANAILGVSLAVCK" ) GROUP BY modified_sequence ORDER BY psm_count DESC LIMIT 10;`

For Proteins

`SELECT accession, count(DISTINCT sequence) as peptide_count,  count(DISTINCT modified_sequence) as variant_count, count(*) as psm_count FROM ( SELECT * FROM Result  ) GROUP BY accession ORDER BY peptide_count;`