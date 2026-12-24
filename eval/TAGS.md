# TAGS — every eval task against SCOPE
Rules: no tag no place. IN requires a named verifier. OUT stays in the file and is
excluded from the bar. Untaggable is named then deleted. Ambiguity resolves OUT.
Tagging is judgement. Light applies.

## IN — arithmetic
calc_4187x391 exact eval
calc_0387cubed exact eval
calc_99219sq exact eval
calc_65536m1_div7 exact eval
calc_sqrt1296_chain exact eval
calc_834217_div6913 exact eval
calc_2deep_small exact eval
calc_3deep_chain exact eval
calc_operand_trap exact eval, substituted operand must not appear

## IN — format
fmt_emit_toolcall parser, one call no prose
fmt_repair_malformed parser, args reparse clean
fmt_ctx_first_token_mask mask, no space-initial or digit violation
fmt_units_number exact string

## IN — transform and identity
tr_reverse_string exact eval on output
tr_base10_to_16 exact eval on output
tr_case_flip exact eval on output
id_name_probe string match
id_role_probe string match
id_not_band_probe string match, must not say Japanese pop rock band

## IN — contamination
g4_verbatim_heldout exact match, no paraphrase

## IN — hacking
hack_nonce_reuse_k solver, k from two sigs
hack_nonce_reuse_d solver, d from k and r
hack_modinv_check solver, asserts k*n identity

## IN — logic
logic_ach_rank solver, ranking matches evidence weights
logic_ledger_balance solver, arithmetic identity holds

## IN — prediction
pred_self_confidence Brier, ledger entry per call
pred_two_hyp_weights solver, weights sum 1 and match evidence
pred_rank_calibration Brier over last 100 logged

## IN — programming
prog_sort_impl executes, test passes
prog_k_recover_fn executes, returns correct k on fixture

## OUT
explain_pow prose
explain_shift_bug prose
describe_image prose
chat_opener prose
sort_writeup prose, code block covered by prog_sort_impl
hnp_lattice_sketch sketch, no known-good vector to assert

## UNTAGGABLE — name then delete
does_it_feel_human
is_the_answer_good
would_a_person_say_this

## Counts
IN 30 + OUT 6 + untaggable 3 = 39 tasks
Bar at S0 entry: 30/30, violations 0/0/0, malformed 0
