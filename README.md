
# TerraTrek - Geotagged NFT Rewards Smart Contract

A **Stacks (Clarity)** smart contract that rewards users with **non-fungible tokens (NFTs)** for completing real-world, **location-based activities**. This system merges geolocation data, gamified rewards, and NFTs to incentivize engagement and exploration — with robust validation, security, and admin controls.

---

## 📖 Overview

This smart contract allows users to:

* Earn **reward points** by completing **activities** tied to specific **real-world coordinates** (latitude/longitude).
* Redeem those points to **mint NFTs** as proof of participation or achievement.
* **Transfer points** between users.
* Manage **locations**, **activities**, and **status** through admin-only functions.

It features enhanced **error handling**, **data validation**, and **safety checks** to ensure fairness and prevent misuse.

---

## 🧱 Core Components

### 🧩 Tokens

* **NFT Type:** `geotagged-nft` — a non-fungible token where each token ID represents a unique geotagged achievement.

---

## ⚙️ Constants & Configuration

| Constant                  | Description                                             |
| ------------------------- | ------------------------------------------------------- |
| `contract-owner`          | The deployer (admin) of the contract                    |
| `min-distance`            | Minimum distance threshold for validating user location |
| `points-threshold`        | Points required to mint an NFT                          |
| `max-locations`           | Maximum number of locations that can be added           |
| `max-points-per-activity` | Upper limit for reward points per activity              |

---

## 🗺️ Data Models

| Map                | Description                                                                         |
| ------------------ | ----------------------------------------------------------------------------------- |
| `locations`        | Stores all geotagged activities (id, name, lat, long, activity type, reward points) |
| `user-completions` | Records which users completed which activities                                      |
| `user-points`      | Tracks user point balances                                                          |
| `minted-nfts`      | Records whether a specific NFT token ID has been minted                             |
| `location-status`  | Tracks whether a location is active or disabled                                     |

---

## 🔐 Admin Functions

| Function              | Description                                        |
| --------------------- | -------------------------------------------------- |
| `add-location`        | Add a new geotagged activity (only contract owner) |
| `set-location-status` | Enable or disable a location (only contract owner) |

---

## 🎯 Core User Functions

| Function            | Description                                                             |
| ------------------- | ----------------------------------------------------------------------- |
| `complete-activity` | Users validate proximity to a geotagged location and earn reward points |
| `mint-nft`          | Users redeem their earned points to mint a geotagged NFT                |
| `transfer-points`   | Transfer earned points to another user                                  |

---

## 🔍 Read-Only Functions

| Function                | Description                                          |
| ----------------------- | ---------------------------------------------------- |
| `get-location`          | Fetch details of a registered location               |
| `get-user-points`       | Get a user’s current point balance                   |
| `get-completion-status` | Check whether a user completed an activity           |
| `is-nft-minted`         | Check if an NFT ID has already been minted           |
| `get-location-status`   | Verify if a location is active                       |
| `get-user-stats`        | Returns user’s total points and NFT mint eligibility |

---

## 🚨 Error Handling

This contract includes detailed error codes for all validation failures.
Examples include:

| Error Code                       | Meaning                                                  |
| -------------------------------- | -------------------------------------------------------- |
| `err-owner-only (u100)`          | Only contract owner can perform this action              |
| `err-invalid-location (u102)`    | Location ID does not exist or is invalid                 |
| `err-insufficient-points (u103)` | User does not have enough points to mint NFT             |
| `err-invalid-coordinates (u104)` | Invalid latitude/longitude provided                      |
| `err-location-disabled (u117)`   | Attempt to complete or interact with a disabled location |

---

## 🧮 Example Workflow

1. **Admin** adds a new location:

   ```clarity
   (add-location u1 "Mt. Fuji Summit" u35400000 u138730000 "Climb the summit" u150)
   ```

2. **User** completes an activity near that location:

   ```clarity
   (complete-activity u1 u35400010 u138730020)
   ```

3. **User** checks points:

   ```clarity
   (get-user-points tx-sender)
   ```

4. **User** mints NFT once threshold reached:

   ```clarity
   (mint-nft u10)
   ```

---

## 🧰 Technical Highlights

* Implements **non-fungible token standard** in Clarity.
* Robust **geo-validation** using proximity checks.
* Prevents double claiming or duplicate NFT minting.
* Supports **reward point economy** with transfer functionality.
* Includes **comprehensive read-only accessors** for front-end integration.

---

## 🧑‍💼 Deployment Notes

* Designed for **Stacks blockchain** (Clarity language).
* Must be deployed by an admin principal (who becomes `contract-owner`).
* Update constants such as `points-threshold`, `max-locations`, and `min-distance` before deployment as needed.

---

