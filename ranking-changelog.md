---
release-version: "4.1"
release-date: "Dec 07, 2026"
versions:
    - date: "Dec 07, 2026"
      round: "4.1"
      note: "No score changes yet for this release."
    - date: "Sep 01, 2026"
      round: "4"
    - date: "Jan 13, 2026"
      round: "3"
      platforms:
          - name: "Extension (Browser)"
            vendors:
                - name: "Rabby"
                  changes:
                      - check: "Disables eth_sign method"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The tester mistakenly selected the wrong score."
    - date: "Dec 12, 2025"
      round: "3"
      platforms:
          - name: "Android"
            vendors:
                - name: "OKX"
                  changes:
                      - check: "Parses EIP-712 objects"
                        changeFrom: 0
                        changeTo: 100
                        reason: "This was a testing error, where initially failed, but subsequently verified working using a USDC ERC-20 permit."
          - name: "Extension (Browser)"
            vendors:
                - name: "OKX"
                  changes:
                      - check: "Automatic Wallet Lock"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Phantom"
                  changes:
                      - check: "Disables eth_sign method"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Rainbow"
                  changes:
                      - check: "Clear interface for ERC20 Approve / Automatic Wallet Lock"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
    - date: "Dec 03, 2025"
      round: "3"
      platforms:
          - name: "Android"
            vendors:
                - name: "imToken"
                  changes:
                      - check: "Alerts on phishing DApps"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The initial test failed due to a mistake in the malicious dApp URL. Once the correct URL was used, the alert was triggered as expected."
                - name: "MetaMask"
                  changes:
                      - check: "List and revoke token approvals"
                        changeFrom: 0
                        changeTo: 100
                        reason: "This feature was initially missed. The feature is located in Browser > Connect > Dashboard > Spending Caps."
                      - check: "Alerts on phishing DApps"
                        changeFrom: 0
                        changeTo: 100
                        reason: "There was a confusion regarding the check description. This feature works on Embedded Browser (but not via WalletConnect)."
          - name: "iOS"
            vendors:
                - name: "Coin Wallet"
                  changes:
                      - check: "Different ChainID"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The tester mistakenly selected the wrong score."
                - name: "imToken"
                  changes:
                      - check: "Robust Authentication"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
                - name: "MetaMask"
                  changes:
                      - check: "Alerts on phishing DApps"
                        changeFrom: 0
                        changeTo: 100
                        reason: "There was a confusion regarding check description. Works on the Embedded Browser."
                - name: "Okto"
                  changes:
                      - check: "Verified URLs"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Rabby Wallet"
                  changes:
                      - check: "dApp Connection Information"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Trust Wallet"
                  changes:
                      - check: "Verified URLs"
                        changeFrom: 100
                        changeTo: 0
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Uniswap"
                  changes:
                      - check: "Alerts on phishing addresses / Interacting with an unknown Address"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The tester mistakenly selected the wrong score."
                - name: "Zerion"
                  changes:
                      - check: "Alerts on phishing addresses"
                        changeFrom: 0
                        changeTo: 100
                        reason: "The tester mistakenly selected the wrong score."

eligibility_changes:
    - date: "Dec 07, 2026"
      round: "4.1"
      added:
          - name: "Kraken Wallet"
            platform: "Mobile"
          - name: "Cake Wallet"
            platform: "Mobile"
          - name: "Coin98"
            platform: "Mobile"
      removed:
          - name: "Tomo"
            platform: "Mobile"
            reason: "Wallet has not been updated for the last 6 months (last update 9/12/2025)."
          - name: "Ctrl Wallet"
            platform: "Mobile"
            reason: "The team announced that the wallet would be permanently shut down and discontinued as of August 3, 2026."
          - name: "Exodus"
            platform: "Mobile"
            reason: "WalletConnect and the dApp browser are no longer available in Exodus Mobile."
          - name: "Ambire"
            platform: "Android"
            reason: "The wallet is undergoing an update, with a new version expected soon. It will be re-added in the next testing round."
          - name: "AlphaWallet"
            platform: "Android"
            reason: "The wallet could not be tested due to malfunctions affecting several requests during the testing period."
          - name: "MEW Wallet"
            platform: "Android"
            reason: "The wallet could not be tested due to malfunctions affecting several requests during the testing period."
    - date: "Sep 01, 2026"
      round: "4"
      removed:
          - name: "Tomo"
            platform: "Extension (Browser)"
            reason: "Extension version has not changed from last testing round (2.0.2)."
          - name: "Frame"
            platform: "Extension (Browser)"
            reason: "Extension version has not changed from last testing round (0.6.11)."
          - name: "Ctrl Wallet"
            platform: "Extension (Browser)"
            reason: "The team announced that the wallet would be permanently shut down and discontinued as of August 3, 2026."
          - name: "Elytro"
            platform: "Extension (Browser)"
            reason: "Elytro has shifted its focus from its browser extension to an agent-oriented wallet interface, making it incompatible with this ranking's testing methodology."
    - date: "Nov 21, 2025"
      round: "3"
      added:
          - name: "NuFi"
            platform: "Extension (Browser)"
            reason: "Added to the wallet ranking to expand browser extension coverage and share testing results with the WalletBeat initiative."
          - name: "Elytro"
            platform: "Extension (Browser)"
            reason: "Added as a browser extension wallet as part of our commitment to transparently share testing results with the WalletBeat initiative."
          - name: "Zengo"
            platform: "Android"
            reason: "Added to expand Android mobile wallet coverage in our evaluation pool."
          - name: "Ctrl"
            platform: "Android"
            reason: "Added to expand Android mobile wallet coverage in our evaluation pool."
          - name: "Binance"
            platform: "Extension (Browser)"
            reason: "Added to broaden browser extension wallet coverage in our evaluation pool."
          - name: "Uniswap"
            platform: "Extension (Browser)"
            reason: "Added to broaden browser extension wallet coverage in our evaluation pool."
          - name: "Zerion"
            platform: "Extension (Browser)"
            reason: "Added to broaden browser extension wallet coverage in our evaluation pool."
      removed:
          - name: "Blockwallet"
            platform: "Extension (Browser)"
            reason: "The project has officially announced a sunset effective January 1, 2026, and is no longer maintained."
          - name: "Taho"
            platform: "Extension (Browser)"
            reason: "Removed from the evaluation pool."
          - name: "Ambire"
            platform: "iOS"
            reason: "The iOS application is currently not available for public download."
          - name: "AlphaWallet"
            platform: "iOS"
            reason: "The mobile application is no longer available for download via standard app stores."
    - date: "Apr 18, 2025"
      round: "2"
      added:
          - name: "Ambire"
            platform: "Extension (Browser)"
            reason: ""
          - name: "Binance"
            platform: "Mobile"
            reason: ""
          - name: "Brave"
            platform: "Extension (Browser)"
            reason: ""
          - name: "Coin98"
            platform: "Extension (Browser)"
            reason: ""
          - name: "Ctrl Wallet"
            platform: "Extension/Mobile"
            reason: ""
          - name: "Family"
            platform: "iOS"
            reason: ""
          - name: "OKX"
            platform: "Mobile"
            reason: ""
          - name: "Okto"
            platform: "Mobile"
            reason: ""
          - name: "Tomo"
            platform: "Extension/Mobile"
            reason: ""
      removed:
          - name: "AlphaWallet"
            platform: "iOS"
            reason: ""
          - name: "Aurox Wallet"
            platform: "Extension (Browser)"
            reason: ""
          - name: "Loopring Wallet"
            platform: "Mobile"
            reason: ""
          - name: "ShapeShift"
            platform: "Mobile"
            reason: ""
          - name: "xDefi Wallet"
            platform: "Extension (Browser)"
            reason: ""
    - date: "Oct 25, 2024"
      round: "1"
      note: "Initial release of Wallet Security Ranking"
---