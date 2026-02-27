# Crowdfunding-Platform-using-Solidity

Raising funds for startups, student projects, social causes, community initiatives, and disaster relief. Traditional crowdfunding platforms like Kickstarter take a large fee and hold contributor funds centrally. This contract enforces the refund guarantee programmatically — if the goal is not met, contributors get their money back automatically, with no platform middleman needed.

**Data Structures**

Campaign — contains: uint256 campaignId, address creator, string title, string description, uint256 goal, uint256 deadline, uint256 totalRaised, bool claimed, bool active.

**State Variables & Mappings**

mapping(uint256 => Campaign) campaigns — stores all campaigns.

mapping(uint256 => mapping(address => uint256)) contributions — tracks each contributor's amount per campaign.

**Functions**

createCampaign(string title, string description, uint256 goal, uint256 durationDays) — anyone can launch a campaign. Sets deadline as block.timestamp + duration.

contribute(uint256 campaignId) payable — any address can send ETH to an active, non-expired campaign.

claimFunds(uint256 campaignId) — callable only by the campaign creator, only if goal is met and deadline has passed, and only once.

refund(uint256 campaignId) — callable by any contributor if the deadline has passed and the goal was not met. Returns their exact contributed amount.

getCampaign(uint256 campaignId) view — returns all campaign details.

getContribution(uint256 campaignId, address contributor) view — returns how much a specific address has contributed.

cancelCampaign(uint256 campaignId) — creator-only function to cancel a campaign before any contributions are made.

**Events**

CampaignCreated(uint256 indexed campaignId, address indexed creator, uint256 goal, uint256 deadline).

ContributionMade(uint256 indexed campaignId, address indexed contributor, uint256 amount, uint256 newTotal).

FundsClaimed(uint256 indexed campaignId, address indexed creator, uint256 amount).

RefundIssued(uint256 indexed campaignId, address indexed contributor, uint256 amount).

CampaignCancelled(uint256 indexed campaignId, address indexed creator).

GoalReached(uint256 indexed campaignId, uint256 totalRaised) — emitted the moment totalRaised crosses the goal threshold.
