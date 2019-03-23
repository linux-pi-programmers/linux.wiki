                                       Topology

  __________             ____________             ____________             __________
 |          |     A     |            |     B     |            |     C     |          |
 |  Peer 1  |1---------2|  Router 1  |3---------4|  Router 2  |5---------6|  Peer 2  |
 |__________|           |____________|           |____________|           |__________|
     9  7                     8                        10
     |  |_____________________|                         |
     |            D                                     |
     |__________________________________________________|
                               E

                                         Link A
                           Network Address : 10.0.1.0/24
                     Interface 1                        Interface 2
             Name         : eth-p1r1-0          Name         : eth-r1p1-0
             IPv4 Address : 10.0.1.1/24         IPv4 Address : 10.0.1.2/24

                                         Link B
                           Network Address : 10.0.2.0/24
                     Interface 3                        Interface 4
             Name         : eth-r1r2-0          Name         : eth-r2r1-0
             IPv4 Address : 10.0.2.2/24         IPv4 Address : 10.0.2.3/24

                                         Link C
                           Network Address : 10.0.3.0/24
                     Interface 5                        Interface 6
             Name         : eth-r2p2-0          Name         : eth-p2r2-0
             IPv4 Address : 10.0.3.3/24         IPv4 Address : 10.0.3.4/24

                                         Link D
                           Network Address : 10.0.4.0/24
                     Interface 7                        Interface 8
             Name         : eth-p1r1-1          Name         : eth-r1p1-1
             IPv4 Address : 10.0.4.1/24         IPv4 Address : 10.0.4.2/24

                                         Link E
                           Network Address : 10.0.5.0/24
                     Interface 9                        Interface 10
             Name         : eth-p1r2-1          Name         : eth-r2p1-1
             IPv4 Address : 10.0.5.1/24         IPv4 Address : 10.0.5.3/24
