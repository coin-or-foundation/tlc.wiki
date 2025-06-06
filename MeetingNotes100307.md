# TLC Meeting October 3, 2007

The TLC will meet by teleconference on October 3, 2007 at 1:30 PM EDT. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

## Agenda

0. Pls encourage nominations/submissions to [CoinCup](http://www.coin-or.org/coinCup/coinCup07.html). Deadline: 10/31/07

1. General repository and build issues
   * Amendments to ensure that only headers intended to be part of the public interface are installed.
   * ASL issues
   * MSVC++ version support
   * Type-punned pointer warnings

2. Repository manager position
   * Elected or appointed?
   * Member of the TLC?

3. INFORMS planning
   * User's meeting
   * Joint meeting with SLB?
   * TLC meeting
   * Elections?

4. Issues with XML pages
   * Getting remaining pages up: inactive projects, unresponsive PMs, etc.
   * Umbrella projects: Is the mechanism what we want?
   * Automatic generation of stable version numbers?
   * Changing location of files: host at projects.coin-or.org?

5. BSP releases?

6. End date for project review?

7. What's next?
   * Unit tests
   * CoinUtils an umbrella project?
   * Simple automated user/usage metrics (?)

## Notes

1. There was a general discussion of build issues, especially with respect to how they are affecting Leo's efforts to release COIN RPMs. The end result was that we will not make any immediate changes in the build system, but that encouraging project managers to pay attention to what header files are being installed for their project probably makes sense and we should pursue this at some point down the road. The issues surrounding ASL have been mostly resolved thanks to Lou. It was thought that we should continue to support MSVC++ 7, but that version 6 support is becoming impractical.

2. It was decided that the repository manager position should be appointed and so can wait until after INFORMS. This person will probably need to attend TLC meetings on a fairly regular basis, but probably won't be an official member of the TLC.

3. There was a discussion of plans for INFORMS. The general feeling was that there is no reason to have a joint meeting with the SLB, but that the TLC could have dinner together before the COIN Cup presentation at INFORMS. Andreas will run for the TLC again, so it doesn't seem necessary to recruit new members at this time.

4. It was agreed to try and get remaining XML pages up as soon as possible and all agreed to pester delinquent PMs. Laci will implement a mechanism for automatically generating stable version numbers to be posted on the XML pages. Matt is working on changing the locations of project-related files.

5. Laci is working on creating final releases for all the BSP codes.

6. A goal of finishing project reviews by INFORMS was set. 

7. Discussion of what's next was tabled.

Respectfully submitted,

Ted Ralphs, TLC Chair