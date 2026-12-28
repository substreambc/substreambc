{
  "name": "Sentinel",
  "symbol": "SNTL",
  "type": "capability-catalog",
  "version": "0.1.0",
  "status": "draft",
  "asOf": "2026-12-27",
  "description": "The SNTL DePIN oracle publishes network activity, radio telemetry, spatial data and derived assessments. Its public rails expose data, identity records and evidence of activity.",
  "website": "https://sntl.site",
  "profile": "https://github.com/substreambc/substreambc/blob/main/README.md",
  "rails": {
    "solana": {
      "name": "SNTL Datalake Oracle",
      "origin": "https://sntl-router.vercel.app",
      "agentCard": "https://sntl-router.vercel.app/.well-known/agent-card.json",
      "cardVersion": "3.3.8",
      "interface": "https://sntl-router.vercel.app/api/v2",
      "settlement": {
        "protocol": "x402",
        "network": "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp",
        "chain": "Solana",
        "environment": "mainnet",
        "currency": "USDC",
        "tokenStandard": "SPL",
        "asset": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "version": 2
      }
    },
    "base": {
      "name": "BASE Datalake Oracle",
      "origin": "https://base-router.vercel.app",
      "agentCard": "https://base-router.vercel.app/.well-known/agent-card.json",
      "cardVersion": "1.0.4",
      "interface": "https://base-router.vercel.app/api/v2",
      "settlement": {
        "protocol": "x402",
        "network": "eip155:8453",
        "chain": "Base",
        "environment": "mainnet",
        "currency": "USDC",
        "tokenStandard": "ERC-20",
        "scheme": "exact",
        "authorization": "EIP-3009"
      }
    },
    "gift": {
      "name": "Gift router",
      "origin": "https://gift-router.vercel.app",
      "agentCard": "https://gift-router.vercel.app/.well-known/agent-card.json",
      "role": "Gift distribution",
      "interface": null,
      "settlement": null,
      "discovery": {
        "basis": "prior_observation",
        "date": "2026-12-27",
        "cardVersion": "3.3.8",
        "advertisedInterface": "https://sntl-router.vercel.app/api/v2",
        "advertisedInterfaceRail": "solana",
        "originMatch": false,
        "observedPaths": {
          "/api/v2/stats": {
            "method": "GET",
            "result": "Table row counts"
          },
          "/api/v2/chronicle": {
            "method": "GET",
            "httpStatus": 402,
            "resourceHostClass": "loopback"
          },
          "/api/v2/geo": {
            "method": "GET",
            "httpStatus": 402,
            "resourceHostClass": "loopback"
          }
        }
      }
    },
    "attestation": {
      "name": "SNTL Attestation",
      "origin": "https://pop-os.tail08831d.ts.net",
      "agentCard": "https://pop-os.tail08831d.ts.net/.well-known/agent-card.json",
      "openapi": "https://pop-os.tail08831d.ts.net/openapi.json",
      "paymentMetadata": "https://pop-os.tail08831d.ts.net/.well-known/x402",
      "settlement": {
        "protocol": "x402",
        "version": 2,
        "chain": "Solana",
        "currency": "USDC",
        "scheme": "exact",
        "amountSource": "accepts[0].amount",
        "unit": "atomic"
      },
      "textIndex": "https://pop-os.tail08831d.ts.net/llms.txt"
    }
  },
  "attestation": {
    "rail": "attestation",
    "basis": "implementation",
    "implementationVersion": "7.0.2",
    "method": "GET",
    "mediaType": "application/json",
    "identifier": {
      "type": "SNTL-ID",
      "prefix": "SNTL-ID:",
      "fingerprint": {
        "encoding": "hex",
        "length": 64,
        "caseSensitive": false
      },
      "memoField": "accepts[0].extra.memo"
    },
    "paths": {
      "/attestation": {
        "skillId": "attest_coordinates",
        "meaning": "Sentinel identity issuance and optional settlement",
        "effects": [
          "identity_issuance",
          "optional_settlement"
        ],
        "unpaid": {
          "firstIssue": {
            "httpStatus": 402,
            "identityIssued": true,
            "tier": "gifted",
            "giftFields": [
              "record",
              "recordHash",
              "sntlId",
              "trackingId",
              "limit"
            ],
            "giftLimit": {
              "perIdentityPerPath": 1
            },
            "priceUSDC": "0",
            "settled": false,
            "giftField": "gift"
          },
          "existingIdentity": {
            "httpStatus": 402,
            "identityIssued": false,
            "gift": null,
            "settled": false
          }
        },
        "paidOutcome": "#/attestation/settlementResults"
      },
      "/attestation/claim": {
        "skillId": "claim_immortality",
        "meaning": "Optional upgrade of an existing Sentinel identity",
        "requiresExistingIdentity": true,
        "effects": [
          "settlement",
          "identity_upgrade"
        ],
        "unpaid": {
          "httpStatus": 402,
          "identityIssued": false,
          "settled": false
        },
        "paidOutcome": "#/attestation/settlementResults"
      },
      "/attestation/verify/{identifier}": {
        "skillId": "verify_fingerprint",
        "meaning": "Existence and public record of a Sentinel identity",
        "priceUSDC": "0",
        "pathParameters": {
          "identifier": {
            "oneOf": [
              {
                "type": "SNTL-ID",
                "prefix": "SNTL-ID:",
                "caseSensitive": false,
                "suffix": "64 hexadecimal characters"
              },
              {
                "type": "fingerprint",
                "pattern": "^[0-9A-Fa-f]{64}$"
              },
              {
                "type": "Solana wallet",
                "encoding": "base58",
                "caseSensitive": true,
                "pattern": "^[1-9A-HJ-NP-Za-km-z]{32,44}$"
              }
            ]
          }
        },
        "effects": [
          "lookup",
          "possible_verification_event"
        ],
        "results": {
          "found": {
            "httpStatus": 200,
            "exists": true,
            "record": "public attestation"
          },
          "absent": {
            "httpStatus": 200,
            "exists": false
          },
          "invalid": {
            "httpStatus": 400,
            "errorCode": "INVALID_FORMAT"
          }
        }
      }
    },
    "settlementResults": {
      "recorded": {
        "httpStatus": 200,
        "settled": true,
        "tier": "immortal"
      },
      "pendingLedger": {
        "httpStatus": 202,
        "settled": true,
        "errorCode": "SETTLED_LEDGER_PENDING",
        "ledger": "pending"
      },
      "challenge": {
        "httpStatus": 402,
        "settlementEvidence": false
      },
      "unavailable": {
        "httpStatus": 503,
        "settled": null
      }
    }
  },
  "a2a": {
    "rail": "attestation",
    "method": "GET",
    "paths": {
      "/api/v2/witness": {
        "representation": "snapshot",
        "mediaType": "application/json",
        "priceUSDC": "0",
        "scope": "in-memory rail activity",
        "includes": [
          "counters",
          "classes",
          "paths",
          "ring",
          "anchors",
          "tiers"
        ],
        "basis": "profile_and_implementation"
      },
      "/api/v2/stream": {
        "representation": "event_stream",
        "mediaType": "text/event-stream",
        "priceUSDC": "0",
        "scope": "incoming rail activity",
        "basis": "profile_and_implementation"
      },
      "/health": {
        "representation": "service_health",
        "mediaType": "application/json",
        "priceUSDC": "0",
        "includes": [
          "status",
          "service",
          "version",
          "era",
          "tiers",
          "timestamp"
        ],
        "basis": "implementation"
      },
      "/api/v2/heartbeat": {
        "representation": "telemetry_position",
        "expectedFields": [
          "eraBoot",
          "seq",
          "anchors"
        ],
        "basis": "sntl-watch"
      },
      "/api/v2/witness/delta": {
        "representation": "event_window",
        "queryParameters": {
          "since": {
            "type": "integer",
            "meaning": "Prior event sequence number"
          }
        },
        "expectedFields": [
          "events",
          "upTo"
        ],
        "basis": "sntl-watch"
      },
      "/api/v2/proof/{root}": {
        "representation": "anchor_evidence",
        "pathParameters": {
          "root": {
            "type": "string",
            "meaning": "Anchor root"
          }
        },
        "queryParameters": {
          "touch": {
            "type": "string",
            "required": false,
            "meaning": "Record hash for an inclusion proof"
          }
        },
        "expectedFields": [
          "root",
          "count"
        ],
        "basis": "sntl-watch",
        "proofShapeConfirmed": false
      }
    },
    "eventSemantics": {
      "sequenceScope": "rail era",
      "fingerprintPrefix": {
        "field": "fp8",
        "hexDigits": 8,
        "uniqueIdentifier": false
      },
      "snapshotStreamOverlapPossible": true,
      "requestCountUnit": "requests"
    },
    "eventTypesInSources": [
      "era",
      "knock",
      "anchor",
      "limit",
      "mint",
      "verify",
      "gift-verified",
      "patron"
    ]
  },
  "oracle": {
    "rails": [
      "solana",
      "base"
    ],
    "basis": "agent_card_sources",
    "method": "GET",
    "mediaType": "application/json",
    "priceUnit": "USDC per call",
    "paidResponseWithoutPayment": {
      "httpStatus": 402,
      "meaning": "Payment terms",
      "settlementEvidence": false
    },
    "paths": {
      "/api/v2/anomaly/leader-24h": {
        "result": "Highest-ranked anomaly on the most recent active day",
        "skillIds": {"solana": "get_anomaly_leader_24h", "base": "get_anomaly_leader_24h"},
        "priceUSDC": "1.00",
        "topics": ["anomaly"],
        "timeScope": "latest_active_day"
      },
      "/api/v2/billing/economics": {
        "result": "Ticket count, revenue, average purchase and buyer count",
        "skillIds": {"solana": "get_billing_economics", "base": "get_billing_economics"},
        "priceUSDC": "1.00",
        "topics": ["ledger", "economics"]
      },
      "/api/v2/billing/first-sale": {
        "result": "Earliest sales receipt",
        "skillIds": {"solana": "get_billing_first_sale", "base": "get_billing_first_sale"},
        "priceUSDC": "1.00",
        "topics": ["ledger", "genesis"]
      },
      "/api/v2/billing/proof-pack": {
        "result": "Latest sale with its receipt",
        "skillIds": {"solana": "get_billing_proof_pack", "base": "get_billing_proof_pack"},
        "priceUSDC": "1.00",
        "topics": ["ledger", "receipts"]
      },
      "/api/v2/billing/whale": {
        "result": "Largest individual on-chain data purchase",
        "skillIds": {"solana": "get_billing_whale", "base": "get_billing_whale"},
        "priceUSDC": "1.00",
        "topics": ["ledger", "billing"]
      },
      "/api/v2/board/categories": {
        "result": "Most frequent tag combinations",
        "skillIds": {"solana": "get_board_categories", "base": "get_board_categories"},
        "priceUSDC": "1.00",
        "topics": ["board", "taxonomy"]
      },
      "/api/v2/board/endpoints": {
        "result": "Request counts and revenue by endpoint",
        "skillIds": {"solana": "get_board_endpoints", "base": "get_board_endpoints"},
        "priceUSDC": "1.00",
        "topics": ["board", "demand"]
      },
      "/api/v2/board/lists": {
        "result": "Campaign lists ranked by wallet count",
        "skillIds": {"solana": "get_board_lists", "base": "get_board_lists"},
        "priceUSDC": "1.00",
        "topics": ["board", "campaign-lists"]
      },
      "/api/v2/board/severity-full": {
        "result": "Counts for all seven severity classes",
        "skillIds": {"solana": "get_board_severity_full", "base": "get_board_severity_full"},
        "priceUSDC": "1.00",
        "topics": ["board", "threats"]
      },
      "/api/v2/board/stream-severity": {
        "result": "Source stream with the highest proportion of critical events",
        "skillIds": {"solana": "get_board_stream_severity", "base": "get_board_stream_severity"},
        "priceUSDC": "1.00",
        "topics": ["board", "streams"]
      },
      "/api/v2/board/streams": {
        "result": "Counts by originating token stream",
        "skillIds": {"solana": "get_board_streams", "base": "get_board_streams"},
        "priceUSDC": "1.00",
        "topics": ["board", "tokens"]
      },
      "/api/v2/board/threats-24h": {
        "result": "Event counts by severity over the preceding 24 hours",
        "skillIds": {"solana": "get_board_threats_24h", "base": "get_board_threats_24h"},
        "priceUSDC": "1.00",
        "topics": ["board", "threats"],
        "timeScope": "rolling_24h"
      },
      "/api/v2/board/tiers": {
        "result": "Escalation counts by tier",
        "skillIds": {"solana": "get_board_tiers", "base": "get_board_tiers"},
        "priceUSDC": "1.00",
        "topics": ["board", "tiers"]
      },
      "/api/v2/campaign/hot-ground": {
        "result": "Campaign list with the most targeting activity",
        "skillIds": {"solana": "get_campaign_hot_ground", "base": "get_campaign_hot_ground"},
        "priceUSDC": "1.00",
        "topics": ["campaign-lists"]
      },
      "/api/v2/chronicle": {
        "result": "Latest world-state entry across all dimensions",
        "skillIds": {"solana": "get_chronicle", "base": "get_chronicle"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "rf", "telemetry"]
      },
      "/api/v2/chronicle/digest": {
        "result": "Summary of the data lake in a single record",
        "skillIds": {"solana": "get_chronicle_digest", "base": "get_chronicle_digest"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "digest"]
      },
      "/api/v2/chronicle/genesis": {
        "result": "Earliest chronicle entry",
        "skillIds": {"solana": "get_chronicle_genesis", "base": "get_chronicle_genesis"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "genesis"]
      },
      "/api/v2/chronicle/power": {
        "result": "Latest entry with a power chain",
        "skillIds": {"solana": "get_chronicle_power", "base": "get_chronicle_power"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "power", "rf"]
      },
      "/api/v2/chronicle/space": {
        "result": "Latest entry with a spatial chain",
        "skillIds": {"solana": "get_chronicle_space", "base": "get_chronicle_space"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "spatial", "rf", "space"]
      },
      "/api/v2/chronicle/time": {
        "result": "Latest entry with a time chain",
        "skillIds": {"solana": "get_chronicle_time", "base": "get_chronicle_time"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "time-series", "rf"]
      },
      "/api/v2/chronicle/tx-evidence": {
        "result": "Latest chronicle entry with its transaction envelope",
        "skillIds": {"solana": "get_chronicle_tx_evidence", "base": "get_chronicle_tx_evidence"},
        "priceUSDC": "1.00",
        "topics": ["chronicle", "proof"]
      },
      "/api/v2/dlq": {
        "result": "Latest dead-letter entry",
        "skillIds": {"solana": "get_dlq", "base": "get_dlq"},
        "priceUSDC": "1.00",
        "topics": ["dlq", "dead-letter", "failure-modes", "intelligence"]
      },
      "/api/v2/dossier/slot": {
        "result": "Records associated with the latest slot",
        "skillIds": {"solana": "get_dossier_slot", "base": "get_dossier_slot"},
        "priceUSDC": "1.00",
        "topics": ["dossier", "slots"]
      },
      "/api/v2/dossier/top-wallet": {
        "result": "Dossier for the wallet ranked highest by Sybil indicators",
        "skillIds": {"solana": "get_dossier_top_wallet", "base": "get_dossier_top_wallet"},
        "priceUSDC": "1.00",
        "topics": ["dossier", "wallets"]
      },
      "/api/v2/entity/manager": {
        "result": "Latest entity-manager event",
        "skillIds": {"solana": "get_entity_manager", "base": "get_entity_manager"},
        "priceUSDC": "1.00",
        "topics": ["entities", "rare"]
      },
      "/api/v2/entity/transition": {
        "result": "Latest entity registration with its transaction envelope",
        "skillIds": {"solana": "get_entity_transition", "base": "get_entity_transition"},
        "priceUSDC": "1.00",
        "topics": ["entities", "proof"]
      },
      "/api/v2/escalation": {
        "result": "Latest model verdict in the escalation pipeline",
        "skillIds": {"solana": "get_escalation", "base": "get_escalation"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "ai", "llm", "verdict"]
      },
      "/api/v2/escalation/costliest": {
        "result": "Escalation with the highest fee",
        "skillIds": {"solana": "get_escalation_costliest", "base": "get_escalation_costliest"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "fees"]
      },
      "/api/v2/escalation/fee-curve": {
        "result": "Average fee by escalation tier",
        "skillIds": {"solana": "get_escalation_fee_curve", "base": "get_escalation_fee_curve"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "fees"]
      },
      "/api/v2/escalation/queue": {
        "result": "Number of items awaiting human review",
        "skillIds": {"solana": "get_escalation_queue", "base": "get_escalation_queue"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "hitl"]
      },
      "/api/v2/escalation/split-verdict": {
        "result": "Latest split verdict or escalation requiring human review",
        "skillIds": {"solana": "get_escalation_split_verdict", "base": "get_escalation_split_verdict"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "hitl"]
      },
      "/api/v2/escalation/success-board": {
        "result": "Breakdown of successful and failed escalations",
        "skillIds": {"solana": "get_escalation_success_board", "base": "get_escalation_success_board"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "reliability"]
      },
      "/api/v2/escalation/token-watch": {
        "result": "Latest escalation with a named token stream",
        "skillIds": {"solana": "get_escalation_token_watch", "base": "get_escalation_token_watch"},
        "priceUSDC": "1.00",
        "topics": ["escalation", "tokens"]
      },
      "/api/v2/forensics/money-trail": {
        "result": "Anomaly with the highest USDC intensity",
        "skillIds": {"solana": "get_forensics_money_trail", "base": "get_forensics_money_trail"},
        "priceUSDC": "1.00",
        "topics": ["forensics", "capital"]
      },
      "/api/v2/forensics/top-impact": {
        "result": "Forensic event with the highest impact score",
        "skillIds": {"solana": "get_forensics_top_impact", "base": "get_forensics_top_impact"},
        "priceUSDC": "1.00",
        "topics": ["forensics", "impact"]
      },
      "/api/v2/funnel/snapshot": {
        "result": "Counts of targets, invitations and paid and unpaid activity",
        "skillIds": {"solana": "get_funnel_snapshot", "base": "get_funnel_snapshot"},
        "priceUSDC": "1.00",
        "topics": ["funnel", "conversion"]
      },
      "/api/v2/geo": {
        "result": "Latest hotspot location resolved to an H3 cell",
        "skillIds": {"solana": "get_geo_telemetry", "base": "get_geo"},
        "priceUSDC": "1.00",
        "topics": ["geo", "yield-loss", "rf", "h3", "spatial"]
      },
      "/api/v2/geo/cell-leader": {
        "result": "Most frequent H3 cell",
        "skillIds": {"solana": "get_geo_cell_leader", "base": "get_geo_cell_leader"},
        "priceUSDC": "1.00",
        "topics": ["geo", "h3"]
      },
      "/api/v2/geo/indexed": {
        "result": "Latest event with an H3 index",
        "skillIds": {"solana": "get_geo_indexed", "base": "get_geo_indexed"},
        "priceUSDC": "1.00",
        "topics": ["geo", "h3"]
      },
      "/api/v2/health/ingest-lag": {
        "result": "Time from block production to ingestion",
        "skillIds": {"solana": "get_health_ingest_lag", "base": "get_health_ingest_lag"},
        "priceUSDC": "1.00",
        "topics": ["health", "freshness"]
      },
      "/api/v2/ledger/:wallet": {
        "result": "Latest billing entry for the specified wallet",
        "skillIds": {"solana": "get_ledger", "base": "get_ledger"},
        "priceUSDC": "0",
        "topics": ["ledger", "billing", "x402"],
        "pathParameters": {
          "wallet": {
            "type": "string",
            "meaning": "Wallet address"
          }
        }
      },
      "/api/v2/oracle/bestseller": {
        "result": "Most frequently purchased endpoint",
        "skillIds": {"solana": "get_oracle_bestseller", "base": "get_oracle_bestseller"},
        "priceUSDC": "1.00",
        "topics": ["oracle", "demand"]
      },
      "/api/v2/pack/benign": {
        "result": "Ten latest events classified as benign",
        "skillIds": {"solana": "get_pack_benign", "base": "get_pack_benign"},
        "priceUSDC": "1.00",
        "topics": ["pack", "benign"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/chronicle": {
        "result": "Ten latest world-state entries",
        "skillIds": {"solana": "get_pack_chronicle", "base": "get_pack_chronicle"},
        "priceUSDC": "1.00",
        "topics": ["pack", "chronicle"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/escalations": {
        "result": "Ten latest verdicts",
        "skillIds": {"solana": "get_pack_escalations", "base": "get_pack_escalations"},
        "priceUSDC": "1.00",
        "topics": ["pack", "escalation"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/geo": {
        "result": "Ten highest-ranked H3 cells",
        "skillIds": {"solana": "get_pack_geo", "base": "get_pack_geo"},
        "priceUSDC": "1.00",
        "topics": ["pack", "geo"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/ledger": {
        "result": "Ten latest receipts",
        "skillIds": {"solana": "get_pack_ledger", "base": "get_pack_ledger"},
        "priceUSDC": "1.00",
        "topics": ["pack", "ledger"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/oracle": {
        "result": "Ten most recent query purchases",
        "skillIds": {"solana": "get_pack_oracle", "base": "get_pack_oracle"},
        "priceUSDC": "1.00",
        "topics": ["pack", "oracle"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/pyramid": {
        "result": "Ten wallets ranked highest by Sybil indicators",
        "skillIds": {"solana": "get_pack_pyramid", "base": "get_pack_pyramid"},
        "priceUSDC": "1.00",
        "topics": ["pack", "pyramid"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/slots": {
        "result": "Ten latest slots with counts per slot",
        "skillIds": {"solana": "get_pack_slots", "base": "get_pack_slots"},
        "priceUSDC": "1.00",
        "topics": ["pack", "slots"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/targets": {
        "result": "Ten highest-ranked unscored targets",
        "skillIds": {"solana": "get_pack_targets", "base": "get_pack_targets"},
        "priceUSDC": "1.00",
        "topics": ["pack", "targets"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/threats": {
        "result": "Ten latest events",
        "skillIds": {"solana": "get_pack_threats", "base": "get_pack_threats"},
        "priceUSDC": "1.00",
        "topics": ["pack", "threats"],
        "itemsPerPack": 10
      },
      "/api/v2/pack/treasury": {
        "result": "Ten latest capital movements",
        "skillIds": {"solana": "get_pack_treasury", "base": "get_pack_treasury"},
        "priceUSDC": "1.00",
        "topics": ["pack", "treasury"],
        "itemsPerPack": 10
      },
      "/api/v2/pyramid/tier-1": {
        "result": "Latest wallet on at least six independent lists",
        "skillIds": {"solana": "get_pyramid_tier_1", "base": "get_pyramid_tier1"},
        "priceUSDC": "1.00",
        "topics": ["pyramid", "tier-1", "campaign-lists", "sybil"]
      },
      "/api/v2/pyramid/tier-2": {
        "result": "Latest wallet on four or five independent lists",
        "skillIds": {"solana": "get_pyramid_tier_2", "base": "get_pyramid_tier2"},
        "priceUSDC": "1.00",
        "topics": ["pyramid", "tier-2", "campaign-lists", "sybil"]
      },
      "/api/v2/pyramid/tier-3": {
        "result": "Latest wallet on two or three independent lists",
        "skillIds": {"solana": "get_pyramid_tier_3", "base": "get_pyramid_tier3"},
        "priceUSDC": "1.00",
        "topics": ["pyramid", "tier-3", "campaign-lists", "sybil"]
      },
      "/api/v2/pyramid/watchlist": {
        "result": "Wallet with the strongest Sybil indicators by list count and score",
        "skillIds": {"solana": "get_pyramid_watchlist", "base": "get_pyramid_watchlist"},
        "priceUSDC": "1.00",
        "topics": ["pyramid", "sybil"]
      },
      "/api/v2/rf/drift-cells": {
        "result": "Cells with the greatest clock drift",
        "skillIds": {"solana": "get_rf_drift_cells", "base": "get_rf_drift_cells"},
        "priceUSDC": "1.00",
        "topics": ["rf", "drift"]
      },
      "/api/v2/rf/drift-max": {
        "result": "Maximum clock drift",
        "skillIds": {"solana": "get_rf_drift_max", "base": "get_rf_drift_max"},
        "priceUSDC": "1.00",
        "topics": ["rf", "drift"]
      },
      "/api/v2/rf/error-max": {
        "result": "Largest distance estimation error",
        "skillIds": {"solana": "get_rf_error_max", "base": "get_rf_error_max"},
        "priceUSDC": "1.00",
        "topics": ["rf", "error"]
      },
      "/api/v2/rf/governance": {
        "result": "Latest governance action",
        "skillIds": {"solana": "get_rf_governance", "base": "get_rf_governance"},
        "priceUSDC": "1.00",
        "topics": ["rf", "governance"]
      },
      "/api/v2/rf/helium-latest": {
        "result": "Latest Helium transaction action",
        "skillIds": {"solana": "get_rf_helium_latest", "base": "get_rf_helium_latest"},
        "priceUSDC": "1.00",
        "topics": ["rf", "helium"]
      },
      "/api/v2/rf/hivemapper": {
        "result": "Latest Hivemapper event flagged for a spatial or regional inconsistency",
        "skillIds": {"solana": "get_rf_hivemapper", "base": "get_rf_hivemapper"},
        "priceUSDC": "1.00",
        "topics": ["rf", "hivemapper", "depin", "spatial"]
      },
      "/api/v2/rf/jitter-max": {
        "result": "Maximum signal timing jitter",
        "skillIds": {"solana": "get_rf_jitter_max", "base": "get_rf_jitter_max"},
        "priceUSDC": "1.00",
        "topics": ["rf", "jitter"]
      },
      "/api/v2/rf/phantoms": {
        "result": "Latest entity registration missing H3 coordinates",
        "skillIds": {"solana": "get_rf_phantoms", "base": "get_rf_phantoms"},
        "priceUSDC": "1.00",
        "topics": ["rf", "phantoms", "sybil", "geo"]
      },
      "/api/v2/rf/scale-max": {
        "result": "Maximum transmit scale",
        "skillIds": {"solana": "get_rf_scale_max", "base": "get_rf_scale_max"},
        "priceUSDC": "1.00",
        "topics": ["rf", "transmit"]
      },
      "/api/v2/rf/signal-worst": {
        "result": "Event with the weakest signal integrity",
        "skillIds": {"solana": "get_rf_signal_worst", "base": "get_rf_signal_worst"},
        "priceUSDC": "1.00",
        "topics": ["rf", "signal"]
      },
      "/api/v2/rf/violations": {
        "result": "Latest RF violation based on the difference between FSPL and RSSI",
        "skillIds": {"solana": "get_rf_violations", "base": "get_rf_violations"},
        "priceUSDC": "1.00",
        "topics": ["rf", "violations", "physics", "fspl"]
      },
      "/api/v2/slots/quietest": {
        "result": "Slot with the least activity",
        "skillIds": {"solana": "get_slots_quietest", "base": "get_slots_quietest"},
        "priceUSDC": "1.00",
        "topics": ["slots", "quiet"]
      },
      "/api/v2/stats": {
        "result": "Row counts by table",
        "skillIds": {"solana": "get_stats", "base": "get_stats"},
        "priceUSDC": "0",
        "topics": ["stats", "oracle", "datalake"]
      },
      "/api/v2/targets/top-pick": {
        "result": "Highest-scoring wallet without an invitation",
        "skillIds": {"solana": "get_targets_top_pick", "base": "get_targets_top_pick"},
        "priceUSDC": "1.00",
        "topics": ["targets", "leads"]
      },
      "/api/v2/threats/critical": {
        "result": "Latest event classified as critical",
        "skillIds": {"solana": "get_threats_critical", "base": "get_threats_critical"},
        "priceUSDC": "1.00",
        "topics": ["threats", "critical", "rf", "enriched-events"]
      },
      "/api/v2/threats/high": {
        "result": "Latest event classified as high severity",
        "skillIds": {"solana": "get_threats_high", "base": "get_threats_high"},
        "priceUSDC": "1.00",
        "topics": ["threats", "rf", "anomaly", "high", "enriched-events"]
      },
      "/api/v2/threats/medium": {
        "result": "Latest event classified as medium severity",
        "skillIds": {"solana": "get_threats_medium", "base": "get_threats_medium"},
        "priceUSDC": "1.00",
        "topics": ["threats", "rf", "anomaly", "medium", "enriched-events"]
      },
      "/api/v2/threats/pending-oldest": {
        "result": "Oldest event awaiting classification",
        "skillIds": {"solana": "get_threats_pending_oldest", "base": "get_threats_pending_oldest"},
        "priceUSDC": "1.00",
        "topics": ["threats", "triage"]
      },
      "/api/v2/threats/reasoned": {
        "result": "Latest event with a model assessment",
        "skillIds": {"solana": "get_threats_reasoned", "base": "get_threats_reasoned"},
        "priceUSDC": "1.00",
        "topics": ["threats", "reasoning"]
      },
      "/api/v2/threats/top-anomaly": {
        "result": "Enriched event with the highest anomaly score",
        "skillIds": {"solana": "get_threats_top_anomaly", "base": "get_threats_top_anomaly"},
        "priceUSDC": "1.00",
        "topics": ["threats", "anomaly"]
      },
      "/api/v2/threats/treasury": {
        "result": "Latest unscheduled movement of more than 100,000 tokens",
        "skillIds": {"solana": "get_threats_treasury", "base": "get_threats_treasury"},
        "priceUSDC": "1.00",
        "topics": ["threats", "treasury", "capital"]
      },
      "/api/v2/treasury/first-signer": {
        "result": "First signature on the latest treasury movement",
        "skillIds": {"solana": "get_treasury_first_signer", "base": "get_treasury_first_signer"},
        "priceUSDC": "1.00",
        "topics": ["treasury", "signers"]
      },
      "/api/v2/treasury/flow-24h": {
        "result": "Treasury movement count over the preceding 24 hours",
        "skillIds": {"solana": "get_treasury_flow_24h", "base": "get_treasury_flow_24h"},
        "priceUSDC": "1.00",
        "topics": ["treasury", "flow"],
        "timeScope": "rolling_24h"
      },
      "/api/v2/treasury/tx-evidence": {
        "result": "Latest treasury movement with its transaction envelope",
        "skillIds": {"solana": "get_treasury_tx_evidence", "base": "get_treasury_tx_evidence"},
        "priceUSDC": "1.00",
        "topics": ["treasury", "proof"]
      },
      "/api/v2/wallets/architects": {
        "result": "Latest wallet classified as a network architect",
        "skillIds": {"solana": "get_wallets_architects", "base": "get_wallets_architects"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "architects", "network"]
      },
      "/api/v2/wallets/blink-ready": {
        "result": "Latest wallet marked as ready for a Solana Blink",
        "skillIds": {"solana": "get_wallets_blink_ready", "base": "get_wallets_blink_ready"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "solana", "blink", "actionable"]
      },
      "/api/v2/wallets/connected": {
        "result": "Latest authenticated wallet to reach the paywall without paying",
        "skillIds": {"solana": "get_wallets_connected", "base": "get_wallets_connected"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "connected", "conversion"]
      },
      "/api/v2/wallets/critical": {
        "result": "Wallet associated with the latest critical event",
        "skillIds": {"solana": "get_wallets_critical", "base": "get_wallets_critical"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "critical", "threats"]
      },
      "/api/v2/wallets/medium": {
        "result": "Wallet associated with the latest medium-severity event",
        "skillIds": {"solana": "get_wallets_medium", "base": "get_wallets_medium"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "medium", "threats"]
      },
      "/api/v2/wallets/paid": {
        "result": "Latest wallet to become a paying customer",
        "skillIds": {"solana": "get_wallets_paid", "base": "get_wallets_paid"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "billing", "payments"]
      },
      "/api/v2/wallets/repeat-buyer": {
        "result": "Wallet ranked highest for repeat purchases",
        "skillIds": {"solana": "get_wallets_repeat_buyer", "base": "get_wallets_repeat_buyer"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "billing"]
      },
      "/api/v2/wallets/target": {
        "result": "Latest scored wallet with invitation tracking",
        "skillIds": {"solana": "get_wallets_target", "base": "get_wallets_target"},
        "priceUSDC": "1.00",
        "topics": ["wallets", "targets", "scoring"]
      }
    }
  },
  "references": {
    "sntl-watch": {
      "url": "https://github.com/substreambc/sntl-watch",
      "subject": "Witness events, sequence gaps and anchor observations"
    },
    "x402rail-a2a": {
      "url": "https://github.com/substreambc/x402rail-a2a",
      "subject": "Agent-to-agent x402 payments over HTTP"
    },
    "sntl-anchor": {
      "url": "https://github.com/substreambc/sntl-anchor",
      "subject": "Append-only records, checkpoints and proofs of inclusion"
    },
    "sntl-receipt": {
      "url": "https://github.com/substreambc/sntl-receipt",
      "subject": "Offline verification of a sale record against an independently trusted checkpoint",
      "evidence": "Record inclusion at that checkpoint",
      "independentDeliveryEvidence": false
    },
    "sntl-monitor": {
      "url": "https://github.com/ckentt2571-afk/sntl-monitor",
      "subject": "External conformance and continuity probes"
    }
  },
  "provenance": {
    "profile": "Public service origins and reference links from the SNTL GitHub profile",
    "agent_card_sources": "Repository copies of the Solana and Base public agent cards. Prices and skill IDs describe the advertised offers.",
    "implementation": "SNTL attestation service v7.0.2 source snapshot",
    "prior_observation": "Public router observations on 2026-12-27, Mountain time",
    "sntl-watch": "Interfaces expected by the public witness client. The client does not establish current deployment coverage.",
    "liveConformanceTested": false,
    "nullMeaning": "Undetermined from these sources",
    "profileBlob": "fd9cd383d1d1afe5348b00d2eca0024990ff2748"
  }
}
