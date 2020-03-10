{
        "id": "[5ur_lAdcQNO3nT6fG43acw][index_name_es5][3]",
        "searches": [
          {
            "query": [
              {
                "type": "FiltersFunctionScoreQuery",
                "description": "function score (+status:[3 TO 3] +user_status:[100 TO 100] +(((text_terms:微信 text_terms:动态 text_terms:搞笑 text_terms:图片 text_terms:500张)^100000.0 (username_terms:微 username_terms:信 username_terms:动 username_terms:态 username_terms:搞 username_terms:笑 username_terms:图 username_terms:片 username_terms:5 username_terms:0 username_terms:0 username_terms:张) hashtags:微信动态搞笑图片500张 (hashtags.keyword:微 hashtags.keyword:信 hashtags.keyword:动 hashtags.keyword:态 hashtags.keyword:搞 hashtags.keyword:笑 hashtags.keyword:图 hashtags.keyword:片 hashtags.keyword:500 hashtags.keyword:张))~1) -link_level:[-2147483648 TO 4] -create_type:{100 102 103 104} -media_type:[5 TO 5] #media_type:{3 5}, functions: [{filter(*:*), function [org.elasticsearch.common.lucene.search.function.FieldValueFactorFunction@eeca89f9]}{filter(*:*), function [org.elasticsearch.common.lucene.search.function.FieldValueFactorFunction@af2591f4]}])",
                "time": "460.5431220ms",
                "time_in_nanos": 460543122,
                "breakdown": {
                  "score": 94848,
                  "build_scorer_count": 50,
                  "match_count": 304740,
                  "create_weight": 1884422,
                  "next_doc": 276789516,
                  "match": 92262257,
                  "create_weight_count": 1,
                  "next_doc_count": 477923,
                  "score_count": 22,
                  "build_scorer": 88729343,
                  "advance": 0,
                  "advance_count": 0
                },
                "children": [
                  {
                    "type": "MatchAllDocsQuery",
                    "description": "*:*",
                    "time": "0.01942000000ms",
                    "time_in_nanos": 19420,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 50,
                      "match_count": 0,
                      "create_weight": 1470,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 16440,
                      "advance": 1437,
                      "advance_count": 22
                    }
                  },
                  {
                    "type": "MatchAllDocsQuery",
                    "description": "*:*",
                    "time": "0.006091000000ms",
                    "time_in_nanos": 6091,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 50,
                      "match_count": 0,
                      "create_weight": 290,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 4885,
                      "advance": 843,
                      "advance_count": 22
                    }
                  },
                  {
                    "type": "",
                    "description": "status:[3 TO 3]",
                    "time": "45.86923200ms",
                    "time_in_nanos": 45869232,
                    "breakdown": {
                      "score": 2446,
                      "build_scorer_count": 100,
                      "match_count": 0,
                      "create_weight": 313,
                      "next_doc": 463,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 2,
                      "score_count": 22,
                      "build_scorer": 17805344,
                      "advance": 27349950,
                      "advance_count": 710591
                    }
                  },
                  {
                    "type": "",
                    "description": "user_status:[100 TO 100]",
                    "time": "35.16548800ms",
                    "time_in_nanos": 35165488,
                    "breakdown": {
                      "score": 841,
                      "build_scorer_count": 100,
                      "match_count": 0,
                      "create_weight": 78,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 22,
                      "build_scorer": 14020660,
                      "advance": 20558365,
                      "advance_count": 585421
                    }
                  },
                  {
                    "type": "BooleanQuery",
                    "description": "((text_terms:微信 text_terms:动态 text_terms:搞笑 text_terms:图片 text_terms:500张)^100000.0 (username_terms:微 username_terms:信 username_terms:动 username_terms:态 username_terms:搞 username_terms:笑 username_terms:图 username_terms:片 username_terms:5 username_terms:0 username_terms:0 username_terms:张) hashtags:微信动态搞笑图片500张 (hashtags.keyword:微 hashtags.keyword:信 hashtags.keyword:动 hashtags.keyword:态 hashtags.keyword:搞 hashtags.keyword:笑 hashtags.keyword:图 hashtags.keyword:片 hashtags.keyword:500 hashtags.keyword:张))~1",
                    "time": "212.1769210ms",
                    "time_in_nanos": 212176921,
                    "breakdown": {
                      "score": 34216,
                      "build_scorer_count": 100,
                      "match_count": 0,
                      "create_weight": 1863433,
                      "next_doc": 93959469,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 477921,
                      "score_count": 22,
                      "build_scorer": 972836,
                      "advance": 114321847,
                      "advance_count": 547076
                    },
                    "children": [
                      {
                        "type": "BoostQuery",
                        "description": "(text_terms:微信 text_terms:动态 text_terms:搞笑 text_terms:图片 text_terms:500张)^100000.0",
                        "time": "9.631924000ms",
                        "time_in_nanos": 9631924,
                        "breakdown": {
                          "score": 620,
                          "build_scorer_count": 71,
                          "match_count": 0,
                          "create_weight": 648212,
                          "next_doc": 2408242,
                          "match": 0,
                          "create_weight_count": 1,
                          "next_doc_count": 16570,
                          "score_count": 1,
                          "build_scorer": 287833,
                          "advance": 6218260,
                          "advance_count": 52114
                        },
                        "children": [
                          {
                            "type": "TermQuery",
                            "description": "text_terms:微信",
                            "time": "1.518847000ms",
                            "time_in_nanos": 1518847,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 44,
                              "match_count": 0,
                              "create_weight": 218554,
                              "next_doc": 272697,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 3312,
                              "score_count": 0,
                              "build_scorer": 120145,
                              "advance": 884234,
                              "advance_count": 19860
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "text_terms:动态",
                            "time": "0.2970120000ms",
                            "time_in_nanos": 297012,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 40,
                              "match_count": 0,
                              "create_weight": 105680,
                              "next_doc": 77776,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 1511,
                              "score_count": 0,
                              "build_scorer": 23732,
                              "advance": 86643,
                              "advance_count": 1629
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "text_terms:搞笑",
                            "time": "1.044149000ms",
                            "time_in_nanos": 1044149,
                            "breakdown": {
                              "score": 475,
                              "build_scorer_count": 43,
                              "match_count": 0,
                              "create_weight": 117948,
                              "next_doc": 439003,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 10275,
                              "score_count": 1,
                              "build_scorer": 33291,
                              "advance": 433488,
                              "advance_count": 9624
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "text_terms:图片",
                            "time": "1.343992000ms",
                            "time_in_nanos": 1343992,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 43,
                              "match_count": 0,
                              "create_weight": 104587,
                              "next_doc": 97490,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 1650,
                              "score_count": 0,
                              "build_scorer": 27805,
                              "advance": 1089720,
                              "advance_count": 22696
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "text_terms:500张",
                            "time": "0.1028770000ms",
                            "time_in_nanos": 102877,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 32,
                              "match_count": 0,
                              "create_weight": 89845,
                              "next_doc": 1882,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 16,
                              "score_count": 0,
                              "build_scorer": 10923,
                              "advance": 176,
                              "advance_count": 2
                            }
                          }
                        ]
                      },
                      {
                        "type": "BooleanQuery",
                        "description": "username_terms:微 username_terms:信 username_terms:动 username_terms:态 username_terms:搞 username_terms:笑 username_terms:图 username_terms:片 username_terms:5 username_terms:0 username_terms:0 username_terms:张",
                        "time": "167.7643990ms",
                        "time_in_nanos": 167764399,
                        "breakdown": {
                          "score": 27594,
                          "build_scorer_count": 73,
                          "match_count": 0,
                          "create_weight": 1059391,
                          "next_doc": 78912912,
                          "match": 0,
                          "create_weight_count": 1,
                          "next_doc_count": 463798,
                          "score_count": 21,
                          "build_scorer": 526672,
                          "advance": 86263962,
                          "advance_count": 509975
                        },
                        "children": [
                          {
                            "type": "TermQuery",
                            "description": "username_terms:微",
                            "time": "0.9954930000ms",
                            "time_in_nanos": 995493,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 63,
                              "match_count": 0,
                              "create_weight": 157081,
                              "next_doc": 398116,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 8952,
                              "score_count": 0,
                              "build_scorer": 47430,
                              "advance": 375780,
                              "advance_count": 8070
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:信",
                            "time": "1.088946000ms",
                            "time_in_nanos": 1088946,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 61,
                              "match_count": 0,
                              "create_weight": 103449,
                              "next_doc": 603413,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 7133,
                              "score_count": 0,
                              "build_scorer": 28184,
                              "advance": 338929,
                              "advance_count": 7776
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:动",
                            "time": "1.481690000ms",
                            "time_in_nanos": 1481690,
                            "breakdown": {
                              "score": 495,
                              "build_scorer_count": 65,
                              "match_count": 0,
                              "create_weight": 83830,
                              "next_doc": 719812,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 17095,
                              "score_count": 1,
                              "build_scorer": 29588,
                              "advance": 619275,
                              "advance_count": 11528
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:态",
                            "time": "0.3044310000ms",
                            "time_in_nanos": 304431,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 53,
                              "match_count": 0,
                              "create_weight": 69141,
                              "next_doc": 108577,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 2144,
                              "score_count": 0,
                              "build_scorer": 18424,
                              "advance": 103877,
                              "advance_count": 2214
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:搞",
                            "time": "1.191021000ms",
                            "time_in_nanos": 1191021,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 63,
                              "match_count": 0,
                              "create_weight": 77499,
                              "next_doc": 640887,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 15400,
                              "score_count": 0,
                              "build_scorer": 24526,
                              "advance": 423842,
                              "advance_count": 8803
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:笑",
                            "time": "3.173339000ms",
                            "time_in_nanos": 3173339,
                            "breakdown": {
                              "score": 5400,
                              "build_scorer_count": 67,
                              "match_count": 0,
                              "create_weight": 84635,
                              "next_doc": 1620239,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 37035,
                              "score_count": 2,
                              "build_scorer": 31741,
                              "advance": 1367883,
                              "advance_count": 26336
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:图",
                            "time": "0.6127630000ms",
                            "time_in_nanos": 612763,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 59,
                              "match_count": 0,
                              "create_weight": 92680,
                              "next_doc": 144204,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 3397,
                              "score_count": 0,
                              "build_scorer": 23886,
                              "advance": 340924,
                              "advance_count": 7612
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:片",
                            "time": "0.5061440000ms",
                            "time_in_nanos": 506144,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 53,
                              "match_count": 0,
                              "create_weight": 75760,
                              "next_doc": 232260,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 5963,
                              "score_count": 0,
                              "build_scorer": 19351,
                              "advance": 169533,
                              "advance_count": 3223
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:5",
                            "time": "24.83637500ms",
                            "time_in_nanos": 24836375,
                            "breakdown": {
                              "score": 1592,
                              "build_scorer_count": 71,
                              "match_count": 0,
                              "create_weight": 78125,
                              "next_doc": 9597759,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 235240,
                              "score_count": 5,
                              "build_scorer": 30713,
                              "advance": 14595447,
                              "advance_count": 297422
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:0",
                            "time": "24.65914600ms",
                            "time_in_nanos": 24659146,
                            "breakdown": {
                              "score": 10906,
                              "build_scorer_count": 71,
                              "match_count": 0,
                              "create_weight": 68378,
                              "next_doc": 8878281,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 234335,
                              "score_count": 12,
                              "build_scorer": 30421,
                              "advance": 15142950,
                              "advance_count": 293791
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:0",
                            "time": "24.96592700ms",
                            "time_in_nanos": 24965927,
                            "breakdown": {
                              "score": 2321,
                              "build_scorer_count": 71,
                              "match_count": 0,
                              "create_weight": 63048,
                              "next_doc": 9167690,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 234335,
                              "score_count": 12,
                              "build_scorer": 31412,
                              "advance": 15173246,
                              "advance_count": 293791
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "username_terms:张",
                            "time": "1.918826000ms",
                            "time_in_nanos": 1918826,
                            "breakdown": {
                              "score": 1330,
                              "build_scorer_count": 69,
                              "match_count": 0,
                              "create_weight": 88174,
                              "next_doc": 765971,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 19937,
                              "score_count": 3,
                              "build_scorer": 31229,
                              "advance": 990079,
                              "advance_count": 22033
                            }
                          }
                        ]
                      },
                      {
                        "type": "TermQuery",
                        "description": "hashtags:微信动态搞笑图片500张",
                        "time": "0.08750400000ms",
                        "time_in_nanos": 87504,
                        "breakdown": {
                          "score": 0,
                          "build_scorer_count": 25,
                          "match_count": 0,
                          "create_weight": 84798,
                          "next_doc": 0,
                          "match": 0,
                          "create_weight_count": 1,
                          "next_doc_count": 0,
                          "score_count": 0,
                          "build_scorer": 2680,
                          "advance": 0,
                          "advance_count": 0
                        }
                      },
                      {
                        "type": "BooleanQuery",
                        "description": "hashtags.keyword:微 hashtags.keyword:信 hashtags.keyword:动 hashtags.keyword:态 hashtags.keyword:搞 hashtags.keyword:笑 hashtags.keyword:图 hashtags.keyword:片 hashtags.keyword:500 hashtags.keyword:张",
                        "time": "0.1173040000ms",
                        "time_in_nanos": 117304,
                        "breakdown": {
                          "score": 0,
                          "build_scorer_count": 25,
                          "match_count": 0,
                          "create_weight": 66079,
                          "next_doc": 0,
                          "match": 0,
                          "create_weight_count": 1,
                          "next_doc_count": 0,
                          "score_count": 0,
                          "build_scorer": 51199,
                          "advance": 0,
                          "advance_count": 0
                        },
                        "children": [
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:微",
                            "time": "0.008693000000ms",
                            "time_in_nanos": 8693,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 6991,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1676,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:信",
                            "time": "0.007913000000ms",
                            "time_in_nanos": 7913,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5884,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 2003,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:动",
                            "time": "0.007626000000ms",
                            "time_in_nanos": 7626,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5712,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1888,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:态",
                            "time": "0.007139000000ms",
                            "time_in_nanos": 7139,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5456,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1657,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:搞",
                            "time": "0.007128000000ms",
                            "time_in_nanos": 7128,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5572,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1530,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:笑",
                            "time": "0.007007000000ms",
                            "time_in_nanos": 7007,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5416,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1565,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:图",
                            "time": "0.007506000000ms",
                            "time_in_nanos": 7506,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5543,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1937,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:片",
                            "time": "0.007121000000ms",
                            "time_in_nanos": 7121,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5441,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1654,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:500",
                            "time": "0.007373000000ms",
                            "time_in_nanos": 7373,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5510,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1837,
                              "advance": 0,
                              "advance_count": 0
                            }
                          },
                          {
                            "type": "TermQuery",
                            "description": "hashtags.keyword:张",
                            "time": "0.007369000000ms",
                            "time_in_nanos": 7369,
                            "breakdown": {
                              "score": 0,
                              "build_scorer_count": 25,
                              "match_count": 0,
                              "create_weight": 5682,
                              "next_doc": 0,
                              "match": 0,
                              "create_weight_count": 1,
                              "next_doc_count": 0,
                              "score_count": 0,
                              "build_scorer": 1661,
                              "advance": 0,
                              "advance_count": 0
                            }
                          }
                        ]
                      }
                    ]
                  },
                  {
                    "type": "IndexOrDocValuesQuery",
                    "description": "link_level:[-2147483648 TO 4]",
                    "time": "33.90143000ms",
                    "time_in_nanos": 33901430,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 50,
                      "match_count": 304457,
                      "create_weight": 1404,
                      "next_doc": 0,
                      "match": 24449022,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 161111,
                      "advance": 8680645,
                      "advance_count": 304740
                    }
                  },
                  {
                    "type": "",
                    "description": "create_type:{100 102 103 104}",
                    "time": "1.352814000ms",
                    "time_in_nanos": 1352814,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 50,
                      "match_count": 0,
                      "create_weight": 625,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 835129,
                      "advance": 510469,
                      "advance_count": 6540
                    }
                  },
                  {
                    "type": "",
                    "description": "media_type:[5 TO 5]",
                    "time": "0.4223780000ms",
                    "time_in_nanos": 422378,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 50,
                      "match_count": 0,
                      "create_weight": 210,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 268137,
                      "advance": 152339,
                      "advance_count": 1641
                    }
                  },
                  {
                    "type": "",
                    "description": "media_type:{3 5}",
                    "time": "89.12388300ms",
                    "time_in_nanos": 89123883,
                    "breakdown": {
                      "score": 0,
                      "build_scorer_count": 100,
                      "match_count": 0,
                      "create_weight": 176,
                      "next_doc": 0,
                      "match": 0,
                      "create_weight_count": 1,
                      "next_doc_count": 0,
                      "score_count": 0,
                      "build_scorer": 54269132,
                      "advance": 34011982,
                      "advance_count": 842492
                    }
                  }
                ]
              }
            ],
            "rewrite_time": 13593,
            "collector": [
              {
                "name": "CancellableCollector",
                "reason": "search_cancelled",
                "time": "0.1407570000ms",
                "time_in_nanos": 140757,
                "children": [
                  {
                    "name": "SimpleTopScoreDocCollector",
                    "reason": "search_top_hits",
                    "time": "0.1231360000ms",
                    "time_in_nanos": 123136
                  }
                ]
              }
            ]
          }
        ],
        "aggregations": [

        ]
      },
