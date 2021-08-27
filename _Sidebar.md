Contents
* [[Home|Home]]
* Case report form definitions
  * [[Forms|Forms]]
  * [[Timepoints|Timepoints]]
  * [[PHOSP ID|PHOSP ID]]
  * [[eConsent Tier 1|eConsent Tier 1]]
  * [[eConsent Tier 2|eConsent Tier 2]]
  * [[Informed consent form|Informed consent form]]
  * [[Split tier consent|Split tier consent]]
  * [[Eligibility checklist|Eligibility checklist]]
  * [[CRF1A part 1|CRF1A part 1]]

`public class Order`
`{`
    `public int OrderId { get; set; }`
    `public int CustomerId { get; set; }`

    `public List<int> Products { get; set; }`
`}`