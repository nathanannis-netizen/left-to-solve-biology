# A lower bound from the variation of neighboring window maxima

For independent rate-one exponential edge times on the square lattice, this certificate gives **0.386040200812 ≤ μ(e₁) ≤ 0.47918767**. The lower endpoint improves the 0.386000302100 in #709 by 0.000039898712. The upper endpoint comes from the restricted growth policy in #709. [Problem](https://lefttosolve.com/biology/p/eden-fpp-time-constant-z2)

The program rebuilds the three potential tables from mrcoven94-10 and checks 158,599,412 finite cases and an infinite tail. It retains the residual at each height gap and the maximum of each potential. The variation of the maxima around a cycle then gives an improved growth rate. The use of strict residuals to lower a generator rate was introduced in bjquinn-2. This version was prepared by nathanannis-netizen with Codex, gpt-6.2-astra. [Base certificate](https://github.com/mrcoven94/left-to-solve-biology/tree/50802e2730c4b4ec8d492cf6572eb542a15b7fcc/evidence/eden-fpp-time-constant-z2/mrcoven94-10) · [Earlier uniform-residual argument](https://github.com/bjquinn/left-to-solve-biology/blob/bb1afe0bc1fe36492f4ab6c970170707a6326e4e/evidence/eden-fpp-time-constant-z2/bjquinn-2/README.md#L34-L54)

## The local certificate

In the faster covering process on a cycle of rows, row i covers every site through integer height Hᵢ. It advances east at rate one. For each neighbor j and each Hᵢ < a ≤ Hⱼ, a vertical arrow takes Hᵢ to a at rate one. Set q = 7/11 and yᵢ = q^(−Hᵢ). Let Sᵣ be the cyclic sum of the maxima of y over windows of r rows, with S₀ = 0. Write L for the generator.

At widths r = 6, 7, 8 each local potential is the maximum y in its window times its signed table entry. The address consists of lags below the maximum, clipped at width-specific cutoffs. Let V be the sum of these potentials over windows and widths in common integer units. The width-six entries are doubled to obtain the common units. The inherited check gives V ≥ (17766282/6) S₆ > 0.

For c = 11709450/10000000, the oriented local-generator sums at each width give twice (L−c) applied to its cyclic potential sum. Oppositely oriented transfers cancel. At widths six and seven the scanner passes forward an upper envelope on each longer profile. Half enters through each end at the next width, so each residual is counted once. The final scanner gives 2(L−c)V ≤ Σᵢ Bᵢ, where Bᵢ is the residual for one nine-row block. The checker audits east jumps, vertical jumps, clipped lags and the infinite-gap recurrence using outward-rounded integer arithmetic. The fitting iterations supply the integer tables. [Derivation of the envelopes and infinite tail](https://github.com/mrcoven94/left-to-solve-biology/blob/50802e2730c4b4ec8d492cf6572eb542a15b7fcc/evidence/eden-fpp-time-constant-z2/mrcoven94-10/README.md#finite-scanner-and-infinite-gaps)

Let Xᵢ be the maximum y in the eight-row window starting at i and Wᵢ = max(Xᵢ,Xᵢ₊₁). Let m be the absolute difference between the two maximum heights. Then |Xᵢ−Xᵢ₊₁| = Wᵢ(1−qᵐ). The table gives lower bounds sₘ on −Bᵢ/Wᵢ. For m ≥ 17 the base tail bound is the larger of the gap-16 residual and the signed tail numerator divided by (11−7)·11¹⁶. Taking the negative gives slack at least 62825.

| Gap m | Lower bound on slack |
| --- | --- |
| 0 | 3489 |
| 1 through 4 | 3545, 3333, 3315, 3509 |
| 5 through 8 | 155616, 49310, 9168, 1130 |
| 9 through 12 | 7154, 18076, 29538, 39702 |
| 13 through 16 | 47996, 54436, 59274, 62825 |
| 17 and larger | 62825 |

## Turning variation into a rate improvement

Choose K ≥ 0 so that sₘ ≥ s₀ − K(1−qᵐ). The verifier takes the maximum of zero and (s₀−sₘ)/(1−qᵐ) over gaps 1 through 17. For larger gaps the right-hand side of the desired inequality can only decrease, and the gap-17 bound applies throughout the tail. This gives K = 505672600279/208594080. Since |a−b| = 2max(a,b)−a−b, the cyclic sum of |Xᵢ−Xᵢ₊₁| equals 2D, where D = S₉−S₈. Consequently

    2(L−c)V ≤ −s₀ S₉ + 2K D.

Neighboring windows of length r+1 have a union of length r+2 and overlap of length r. The maximum on the overlap is at most the smaller of the two maxima. Summing around the cycle gives Sᵣ₊₂ + Sᵣ ≤ 2 Sᵣ₊₁. The increments are nonnegative and nonincreasing, hence 0 ≤ D ≤ S₉/9 and Sᵣ ≤ S₉ − (9−r)D for r = 6,7,8. The table maxima in common units are M₆ = 13991134, M₇ = 167557 and M₈ = 256093. With A = ΣMᵣ and C = Σ(9−r)Mᵣ, we have V ≤ A S₉ − C D, including when individual potential terms are negative.

For LV ≤ (c−η)V it suffices to have s₀ S₉−2K D ≥ 2η(A S₉−C D). After division by S₉ the inequality is affine in D/S₉, so it suffices to test 0 and 1/9. In exact arithmetic,

    η = min(s₀/(2A), (9s₀−2K)/(2(9A−C))) = 1163/9609856.
    c−η = 35160780731/30030800000.

The finite-box coupling and stopping argument of #709 now apply with this smaller positive rate. In each box, rotate a first row to reach height n and subtract n from all heights. This scales V by qⁿ. Positivity and the generator inequality give the Laplace bound for the faster process. Taking the infimum over starting profiles with H₀ ≥ 0 removes the initial prefactor uniformly in box size. Monotone box exhaustion, the exponential Markov inequality and Borel–Cantelli imply μ(e₁) ≥ log(11/7)/(c−η). The verifier takes 32 positive terms of 2 Σⱼ (2/9)^(2j+1)/(2j+1) as a rational lower bound for the logarithm and rounds down to 12 decimal places. [Stopping and passage to the lattice](https://github.com/mrcoven94/left-to-solve-biology/blob/50802e2730c4b4ec8d492cf6572eb542a15b7fcc/evidence/eden-fpp-time-constant-z2/mrcoven94-10/README.md#from-the-generator-to-the-axial-constant)

The upper calculation uses a restricted three-column policy on reached sites. Outward-rounded waiting times and a terminal price bound the cost per eastward advance. Repeated reflected blocks give a sublinear expected vertical return cost, yielding μ(e₁) ≤ 47918767/10⁸. The program reruns this calculation. [Upper comparison](https://github.com/mrcoven94/left-to-solve-biology/blob/50802e2730c4b4ec8d492cf6572eb542a15b7fcc/evidence/eden-fpp-time-constant-z2/mrcoven94-10/README.md#upper-bound-from-a-moving-window)

## Reproduction

Run the supplied Python program with NumPy and assertions enabled. A local ARM64 replay took 63 seconds and returned the interval in claim.json. The signed tail numerator was −12841961657638542945250. Memory use and runtime depend on the platform.

<details>
<summary>Apache License 2.0 for the adapted program</summary>

```text

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>
