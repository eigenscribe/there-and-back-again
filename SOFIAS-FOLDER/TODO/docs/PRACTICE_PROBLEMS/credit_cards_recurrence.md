sdafd

---
```md
```md
# Credit Card Balances as a Recurrence

*A signal-processing view of interest, payments, and balance estimates*

A credit-card balance can be described as a sequence of values. From one billing step to the next, interest changes the balance, purchases add to it, and payments reduce it.

A simple model is

\[
B_{k+1} = (1+i)B_k + C_k - P_k
\]

where:

- \(B_k\) is the balance at the start of step \(k\)
- \(i\) is the interest rate applied during that step
- \(C_k\) is the amount of new charges and fees
- \(P_k\) is the payment
- \(B_{k+1}\) is the balance at the next step

This recurrence is a useful framework for understanding how balances evolve. Actual card terms can use daily accrual, average daily balances, different APR buckets, fees, grace periods, and other rules. The model must match those rules to predict a real account exactly.

## 1. Rates and basic terms

### APR and periodic rate

The APR \(r\) is a quoted annual rate. To use it in a step-by-step recurrence, convert it to a rate for each step.

If the APR is nominal and interest is compounded \(n\) times per year, the periodic rate is

\[
i = \frac{r}{n}
\]

For example, at 18% APR with monthly compounding,

\[
i = \frac{0.18}{12} = 0.015
\]

or 1.5% per month.

For daily compounding using a 365-day year, the daily periodic rate is approximately \(0.18/365\). Some account terms use a different day-count convention, such as 360 days, so the card agreement matters.

### Effective annual rate

The effective annual rate (EAR, also called APY in some contexts) includes the effect of compounding:

\[
\text{EAR} = \left(1+\frac{r}{n}\right)^n - 1
\]

At 18% nominal APR, this is about 19.56% with monthly compounding and 19.72% with daily compounding. APR and effective annual cost are therefore not always the same number.

### Growth factor

Define the per-step growth factor as

\[
\lambda = 1+i
\]

Then the balance recurrence becomes

\[
B_{k+1} = \lambda B_k + C_k - P_k
\]

Because \(\lambda > 1\) when the rate is positive, an unpaid balance grows over time.

## 2. Three clocks on a credit card

Three kinds of events affect the account, and they need not happen at the same time.

| Clock | Typical timing | What happens |
|---|---|---|
| Interest accrual | Daily | Interest builds on the balance under the card's terms. |
| Interest posting | Daily or once per statement cycle | Accrued interest is added to the amount owed. |
| Payments and charges | Whenever transactions occur | Payments reduce the balance; purchases and fees increase it. |

For a simplified daily-compounding model,

\[
b_{t+1} = b_t\left(1+\frac{r}{365}\right) + c_t - p_t
\]

where \(b_t\) is the balance on day \(t\), and \(c_t\) and \(p_t\) are charges and payments on that day.

A common average-daily-balance approximation is

\[
I \approx \text{ADB}\times \frac{r}{365}\times d
\]

where ADB is the average daily balance during the cycle and \(d\) is the number of days in that cycle. The exact calculation depends on the account's terms.

This timing explains why paying earlier can reduce interest: it lowers the balance for more days in the cycle. It also explains trailing interest. Interest may have accrued before a payoff but not yet appeared on a statement, so a later statement can still show a small amount due.

A grace period can change the result substantially. When an account qualifies for a purchase grace period and the full statement balance is paid by the due date, purchases may avoid interest. The card agreement defines the conditions.

## 3. What the recurrence tells us

For clarity, suppose there are no new charges and the same payment \(P\) is made each step:

\[
B_{k+1} = \lambda B_k - P
\]

### No payments

If \(P=0\), then

\[
B_k = B_0\lambda^k
\]

The balance grows by the same factor each step.

### Constant payment

With a constant payment, the balance after \(k\) steps is

\[
B_k = B_0\lambda^k - P\frac{\lambda^k-1}{i}
\]

This formula assumes the payment is applied once per step under the stated recurrence. Real statements can differ because of transaction timing and interest-calculation rules.

A payment reduces the principal only to the extent that it exceeds the interest charged for that step. At the starting balance, that interest is \(iB_0\). If \(P \leq iB_0\), the payment does not initially reduce the balance under this simple model.

When \(P > iB_0\), the model's payoff time, measured in steps, is

\[
N = \frac{-\ln\left(1-\frac{iB_0}{P}\right)}{\ln(1+i)}
\]

The actual final payment may be smaller than the regular payment, and the payoff date can shift with statement timing or changing rates.

### Example

Suppose the starting balance is \$1,000, the monthly rate is 1.5%, and the payment is \$50 per month.

The first month's interest is

\[
0.015 \times \$1{,}000 = \$15
\]

So, before considering other transactions, \$35 of the payment reduces the balance. The simple recurrence estimates payoff in about 24 months.

### A balance threshold for a fixed payment

For a fixed payment \(P\), the balance

\[
B^* = \frac{P}{i}
\]

is a threshold in this simplified model. At \(B^*\), the interest \(iB^*\) equals the payment, so the balance stays constant. Below it, the balance declines; above it, the balance increases.

This threshold assumes there are no new charges and that the rate and payment remain fixed. If a fixed charge \(C\) is added each step, the recurrence is \(B_{k+1}=\lambda B_k+C-P\), and the corresponding fixed balance is

\[
B^* = \frac{P-C}{i}
\]

when that value is meaningful for the account.

## 4. Multiple rates and transaction types

A card can have separate balances for purchases, cash advances, and promotional offers. A simplified model represents them as a vector:

\[
\mathbf{B}_{k+1} = \Lambda \mathbf{B}_k + \mathbf{u}_k
\]

Here, \(\Lambda\) contains the growth factors for the different balance categories, and \(\mathbf{u}_k\) represents charges and payments assigned to each category.

In this model, a category with a higher rate tends to grow faster if it remains unpaid. Payment-allocation rules determine how payments are divided among categories. The card agreement and applicable law govern those rules; a single-rate recurrence cannot capture them by itself.

## 5. The signal-processing analogy

A balance over time can be treated as a signal: time is the horizontal axis, and the account balance is the signal's value. A processor, spreadsheet, or account system may sample that balance at particular times and use a recurrence to compute or estimate later values.

This analogy helps describe what sampling can and cannot tell us. It does not mean a credit-card balance is necessarily a smooth or band-limited signal.

### Sampling interval and Nyquist frequency

Suppose a balance is recorded at equal intervals of \(\Delta t\), such as once per day. The sampling frequency is

\[
f_s = \frac{1}{\Delta t}
\]

and the Nyquist frequency is

\[
f_N = \frac{f_s}{2} = \frac{1}{2\Delta t}
\]

The Nyquist frequency is the highest frequency that can, in principle, be represented without ambiguity when a signal is uniformly sampled and band-limited below that frequency. In discrete-time terms, it corresponds to \(\pi\) radians per sample.

For daily samples, \(f_s\) is one sample per day, so the Nyquist frequency is half a cycle per day. For monthly samples, it is half a cycle per month.

### What Nyquist means for a balance

If an account balance is sampled only once per month, fast changes within the month can be missed. For example, a purchase followed by a payment may occur between samples. Monthly snapshots alone may not reveal when either event occurred or how the balance changed in between.

If the sampling rate is too low, a rapidly changing pattern can appear to be a slower, different pattern. This is called aliasing. In account analysis, it means that the observed sequence of monthly balances may not uniquely reveal the timing or frequency of within-month changes.

The classical Nyquist guarantee requires a uniformly sampled, band-limited signal. Account balances often change in steps when transactions post, and step changes are not strictly band-limited. So Nyquist gives a useful warning about missing fast behavior; it does not, by itself, guarantee that monthly or daily balance samples capture every transaction accurately.

A practical rule is to sample at the time scale of the events you need to understand. Daily records are more informative than monthly snapshots about daily balance changes, but transaction-level records and the account's interest rules may still be needed to reconstruct the exact amount charged.

## 6. Predicted balance and actual balance

A processor can use a recurrence to compute a predicted balance. If all of the following are true:

1. the recurrence exactly matches the account's rules;
2. the starting balance is correct;
3. every charge, payment, fee, rate change, and posting date is included; and
4. calculations use the same rounding and timing conventions as the account,

then the predicted and actual balances are equal at each modeled step.

That equality follows directly from the recurrence: with the same starting value and the same inputs, applying the same update rule produces the same next value, and then the same value at every later step.

When the predicted and actual balances differ, the gap can point to noise, missing information, or a model mismatch. Possible causes include an unrecorded transaction, a different day-count convention, an APR change, a fee, delayed posting, rounding, or an incorrect assumption about how interest is calculated.

One way to describe the difference is the prediction error

\[
e_k = B_k^{\text{actual}} - B_k^{\text{predicted}}
\]

If the rule is only approximately known, a more general error model is

\[
e_{k+1} = \lambda e_k + \eta_k
\]

where \(\eta_k\) represents new discrepancies introduced during step \(k\), such as noise, omitted transactions, or a change in the account rules. If the recurrence is exact and every input is known, then \(\eta_k=0\) and an initially correct prediction stays exact.

This distinction matters: signal-processing ideas can help analyze sampled and noisy observations, while the recurrence provides a model for computing balance values. The Nyquist frequency describes limits on recovering temporal patterns from samples; it does not make an incorrect recurrence accurate.

## 7. The spectral view

For the recurrence

\[
B_{k+1} = \lambda B_k + u_k
\]

where \(u_k\) is the net input from charges and payments, the balance responds to past inputs over time. A charge made earlier has more steps in which to accrue interest than an otherwise identical later charge.

The input-to-balance transfer function, using the usual \(z\)-transform convention, is

\[
H(z) = \frac{1}{1-\lambda z^{-1}}
      = \frac{z}{z-\lambda}
\]

The system has a pole at \(z=\lambda\). With positive interest, \(\lambda>1\), so the pole lies outside the unit circle: without sufficient payments, the recurrence is unstable in the sense that small unpaid amounts grow.

A frequency-response calculation can describe how the model responds to repeating patterns of charges and payments. It does not imply that an account settles to a steady balance. With a positive rate and no balancing input, the balance continues to grow.

## 8. The continuous-time connection

A simple continuous-time model is

\[
\frac{dB}{dt} = rB - p
\]

where \(p\) is a constant payment rate per year. Its solution is

\[
B(t) = \frac{p}{r} + \left(B_0-\frac{p}{r}\right)e^{rt}
\]

The continuous model's balance threshold is \(p/r\). As in the discrete model, a balance below this threshold declines, while one above it grows, under the model's assumptions.

Using a time step \(h\), the forward Euler approximation is

\[
B_{k+1} = B_k + h(rB_k-p)
\]

or

\[
B_{k+1} = (1+rh)B_k - hp
\]

This is a recurrence with growth factor \(1+rh\) and step payment \(hp\). It is an approximation to the continuous model. The precise difference between discrete and continuous compounding depends on the rate convention and time step.

For continuous compounding, the equivalent annual growth factor is \(e^r\). For compounding \(n\) times per year, it is \((1+r/n)^n\), which approaches \(e^r\) as \(n\) increases.

The average-daily-balance calculation also has an area interpretation: interest is approximately the daily rate multiplied by the sum of daily balances. In continuous notation, this resembles

\[
I \approx r\int_{\text{cycle}} B(t)\,dt
\]

The integral is the area under the balance-versus-time curve. Paying earlier generally reduces that area and therefore reduces interest, assuming the same rate and no other changes.

## 9. Takeaways

- A recurrence gives a compact way to model balance growth, charges, and payments.
- The recurrence predicts the actual balance exactly only when it matches the account rules and uses complete, correct inputs.
- APR, periodic rate, and effective annual rate describe different quantities.
- Under a fixed-rate, fixed-payment model with no new charges, \(P/i\) is the balance threshold where payment equals interest.
- Earlier payments can reduce interest by lowering the balance sooner in the cycle.
- Nyquist frequency describes how fast a sampled signal can vary before its patterns become ambiguous. Sparse account snapshots can miss transaction timing and within-cycle balance changes.
- Real account calculations depend on the card's terms, transaction timing, rate buckets, fees, and payment-allocation rules.
```
