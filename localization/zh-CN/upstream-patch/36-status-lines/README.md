# 36-status-lines

game/party/Party.cpp 里的状态栏提示（m_lastStatus = "item unequipped" 等 27 条）是硬编码英文，没有经过 Engine::tr()，
所以显示英文。这里先备好译文（msgid 与代码一致）；需作者把这些字符串包进 Engine::tr() 后生效。
