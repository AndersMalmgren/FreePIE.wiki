<ul>
  <li>
    ahrsImu<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
    </ul>
  </li>
  <li>
    android<ul>
      <li>
        googlePitch <code>Double googlePitch</code>
      </li>
      <li>
        googleRoll <code>Double googleRoll</code>
      </li>
      <li>
        googleYaw <code>Double googleYaw</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        raw <code>RawGlobal raw</code><ul>
          <li>
            ax <code>Double ax</code>
          </li>
          <li>
            ay <code>Double ay</code>
          </li>
          <li>
            az <code>Double az</code>
          </li>
          <li>
            gx <code>Double gx</code>
          </li>
          <li>
            gy <code>Double gy</code>
          </li>
          <li>
            gz <code>Double gz</code>
          </li>
          <li>
            mx <code>Double mx</code>
          </li>
          <li>
            my <code>Double my</code>
          </li>
          <li>
            mz <code>Double mz</code>
          </li>
        </ul>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
  <li>
    AxisTypes <code>Enum</code><ul>
      <li>
        Dial <code>Dial = 7</code>
      </li>
      <li>
        Slider <code>Slider = 4</code>
      </li>
      <li>
        X <code>X = 0</code>
      </li>
      <li>
        XRotation <code>XRotation = 5</code>
      </li>
      <li>
        Y <code>Y = 1</code>
      </li>
      <li>
        YRotation <code>YRotation = 6</code>
      </li>
      <li>
        ZAxis <code>ZAxis = 2</code>
      </li>
      <li>
        ZRotation <code>ZRotation = 3</code>
      </li>
    </ul>
  </li>
  <li>
    cinemizer<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
    </ul>
  </li>
  <li>
    diagnostics<ul>
      <li>
        debug <code>void debug (String format,Object[] args)</code>
      </li>
      <li>
        debug <code>void debug (Object arg)</code>
      </li>
      <li>
        watch <code>void watch (Object value)</code>
      </li>
    </ul>
  </li>
  <li>
    filters<ul>
      <li>
        continuousRotation <code>Double continuousRotation (Double x)</code>
      </li>
      <li>
        continuousRotation <code>Double continuousRotation (Double x,Units unit)</code>
      </li>
      <li>
        deadband <code>Double deadband (Double x,Double deadZone,Double minY,Double maxY)</code>
      </li>
      <li>
        deadband <code>Double deadband (Double x,Double deadZone)</code>
      </li>
      <li>
        delta <code>Double delta (Double x)</code>
      </li>
      <li>
        ensureMapRange <code>Double ensureMapRange (Double x,Double xMin,Double xMax,Double yMin,Double yMax)</code>
      </li>
      <li>
        mapRange <code>Double mapRange (Double x,Double xMin,Double xMax,Double yMin,Double yMax)</code>
      </li>
      <li>
        simple <code>Double simple (Double x,Double smoothing)</code>
      </li>
      <li>
        stopWatch <code>Boolean stopWatch (Boolean state,Int32 milliseconds)</code>
      </li>
    </ul>
  </li>
  <li>
    freeImu<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
    </ul>
  </li>
  <li>
    freePieIO<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        x <code>Single x</code>
      </li>
      <li>
        y <code>Single y</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
      <li>
        z <code>Single z</code>
      </li>
    </ul>
  </li>
  <li>
    freespace<ul>
      <li>
        continuousYawMode <code>Boolean continuousYawMode</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
  <li>
    freeTrack<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        x <code>Single x</code>
      </li>
      <li>
        y <code>Single y</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
      <li>
        z <code>Single z</code>
      </li>
    </ul>
  </li>
  <li>
    hydra<ul>
      <li>
        bumper <code>Boolean bumper</code>
      </li>
      <li>
        enabled <code>Boolean enabled</code>
      </li>
      <li>
        enableHemisphereTracking <code>void enableHemisphereTracking ()</code>
      </li>
      <li>
        four <code>Boolean four</code>
      </li>
      <li>
        isDocked <code>Boolean isDocked</code>
      </li>
      <li>
        joybutton <code>Boolean joybutton</code>
      </li>
      <li>
        joyx <code>Single joyx</code>
      </li>
      <li>
        joyy <code>Single joyy</code>
      </li>
      <li>
        one <code>Boolean one</code>
      </li>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        q0 <code>Single q0</code>
      </li>
      <li>
        q1 <code>Single q1</code>
      </li>
      <li>
        q2 <code>Single q2</code>
      </li>
      <li>
        q3 <code>Single q3</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        side <code>Char side</code>
      </li>
      <li>
        start <code>Boolean start</code>
      </li>
      <li>
        three <code>Boolean three</code>
      </li>
      <li>
        trigger <code>Single trigger</code>
      </li>
      <li>
        two <code>Boolean two</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        x <code>Single x</code>
      </li>
      <li>
        y <code>Single y</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
      <li>
        z <code>Single z</code>
      </li>
    </ul>
  </li>
  <li>
    iPad<ul>
      <li>
        continuousYawMode <code>Boolean continuousYawMode</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
  <li>
    iPhone<ul>
      <li>
        continuousYawMode <code>Boolean continuousYawMode</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
  <li>
    iPod<ul>
      <li>
        continuousYawMode <code>Boolean continuousYawMode</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
  <li>
    joystick<ul>
      <li>
        getDown <code>Boolean getDown (Int32 button)</code>
      </li>
      <li>
        getPressed <code>Boolean getPressed (Int32 button)</code>
      </li>
      <li>
        pov <code>Int32[] pov</code>
      </li>
      <li>
        setRange <code>void setRange (Int32 lowerRange,Int32 upperRange)</code>
      </li>
      <li>
        sliders <code>Int32[] sliders</code>
      </li>
      <li>
        x <code>Int32 x</code>
      </li>
      <li>
        xRotation <code>Int32 xRotation</code>
      </li>
      <li>
        y <code>Int32 y</code>
      </li>
      <li>
        yRotation <code>Int32 yRotation</code>
      </li>
      <li>
        z <code>Int32 z</code>
      </li>
      <li>
        zRotation <code>Int32 zRotation</code>
      </li>
    </ul>
  </li>
  <li>
    Key <code>Enum</code><ul>
      <li>
        A <code>A = 10</code>
      </li>
      <li>
        AbntC1 <code>AbntC1 = 36</code>
      </li>
      <li>
        AbntC2 <code>AbntC2 = 37</code>
      </li>
      <li>
        Apostrophe <code>Apostrophe = 38</code>
      </li>
      <li>
        Applications <code>Applications = 39</code>
      </li>
      <li>
        AT <code>AT = 40</code>
      </li>
      <li>
        AX <code>AX = 41</code>
      </li>
      <li>
        B <code>B = 11</code>
      </li>
      <li>
        Backslash <code>Backslash = 43</code>
      </li>
      <li>
        Backspace <code>Backspace = 42</code>
      </li>
      <li>
        C <code>C = 12</code>
      </li>
      <li>
        Calculator <code>Calculator = 44</code>
      </li>
      <li>
        CapsLock <code>CapsLock = 45</code>
      </li>
      <li>
        Colon <code>Colon = 46</code>
      </li>
      <li>
        Comma <code>Comma = 47</code>
      </li>
      <li>
        Convert <code>Convert = 48</code>
      </li>
      <li>
        D <code>D = 13</code>
      </li>
      <li>
        D0 <code>D0 = 0</code>
      </li>
      <li>
        D1 <code>D1 = 1</code>
      </li>
      <li>
        D2 <code>D2 = 2</code>
      </li>
      <li>
        D3 <code>D3 = 3</code>
      </li>
      <li>
        D4 <code>D4 = 4</code>
      </li>
      <li>
        D5 <code>D5 = 5</code>
      </li>
      <li>
        D6 <code>D6 = 6</code>
      </li>
      <li>
        D7 <code>D7 = 7</code>
      </li>
      <li>
        D8 <code>D8 = 8</code>
      </li>
      <li>
        D9 <code>D9 = 9</code>
      </li>
      <li>
        Delete <code>Delete = 49</code>
      </li>
      <li>
        DownArrow <code>DownArrow = 50</code>
      </li>
      <li>
        E <code>E = 14</code>
      </li>
      <li>
        End <code>End = 51</code>
      </li>
      <li>
        Equals <code>Equals = 52</code>
      </li>
      <li>
        Escape <code>Escape = 53</code>
      </li>
      <li>
        F <code>F = 15</code>
      </li>
      <li>
        F1 <code>F1 = 54</code>
      </li>
      <li>
        F10 <code>F10 = 63</code>
      </li>
      <li>
        F11 <code>F11 = 64</code>
      </li>
      <li>
        F12 <code>F12 = 65</code>
      </li>
      <li>
        F13 <code>F13 = 66</code>
      </li>
      <li>
        F14 <code>F14 = 67</code>
      </li>
      <li>
        F15 <code>F15 = 68</code>
      </li>
      <li>
        F2 <code>F2 = 55</code>
      </li>
      <li>
        F3 <code>F3 = 56</code>
      </li>
      <li>
        F4 <code>F4 = 57</code>
      </li>
      <li>
        F5 <code>F5 = 58</code>
      </li>
      <li>
        F6 <code>F6 = 59</code>
      </li>
      <li>
        F7 <code>F7 = 60</code>
      </li>
      <li>
        F8 <code>F8 = 61</code>
      </li>
      <li>
        F9 <code>F9 = 62</code>
      </li>
      <li>
        G <code>G = 16</code>
      </li>
      <li>
        Grave <code>Grave = 69</code>
      </li>
      <li>
        H <code>H = 17</code>
      </li>
      <li>
        Home <code>Home = 70</code>
      </li>
      <li>
        I <code>I = 18</code>
      </li>
      <li>
        Insert <code>Insert = 71</code>
      </li>
      <li>
        J <code>J = 19</code>
      </li>
      <li>
        K <code>K = 20</code>
      </li>
      <li>
        Kana <code>Kana = 72</code>
      </li>
      <li>
        Kanji <code>Kanji = 73</code>
      </li>
      <li>
        L <code>L = 21</code>
      </li>
      <li>
        LeftAlt <code>LeftAlt = 77</code>
      </li>
      <li>
        LeftArrow <code>LeftArrow = 76</code>
      </li>
      <li>
        LeftBracket <code>LeftBracket = 74</code>
      </li>
      <li>
        LeftControl <code>LeftControl = 75</code>
      </li>
      <li>
        LeftShift <code>LeftShift = 78</code>
      </li>
      <li>
        LeftWindowsKey <code>LeftWindowsKey = 79</code>
      </li>
      <li>
        M <code>M = 22</code>
      </li>
      <li>
        Mail <code>Mail = 80</code>
      </li>
      <li>
        MediaSelect <code>MediaSelect = 81</code>
      </li>
      <li>
        MediaStop <code>MediaStop = 82</code>
      </li>
      <li>
        Minus <code>Minus = 83</code>
      </li>
      <li>
        Mute <code>Mute = 84</code>
      </li>
      <li>
        MyComputer <code>MyComputer = 85</code>
      </li>
      <li>
        N <code>N = 23</code>
      </li>
      <li>
        NextTrack <code>NextTrack = 86</code>
      </li>
      <li>
        NoConvert <code>NoConvert = 87</code>
      </li>
      <li>
        NumberLock <code>NumberLock = 88</code>
      </li>
      <li>
        NumberPad0 <code>NumberPad0 = 89</code>
      </li>
      <li>
        NumberPad1 <code>NumberPad1 = 90</code>
      </li>
      <li>
        NumberPad2 <code>NumberPad2 = 91</code>
      </li>
      <li>
        NumberPad3 <code>NumberPad3 = 92</code>
      </li>
      <li>
        NumberPad4 <code>NumberPad4 = 93</code>
      </li>
      <li>
        NumberPad5 <code>NumberPad5 = 94</code>
      </li>
      <li>
        NumberPad6 <code>NumberPad6 = 95</code>
      </li>
      <li>
        NumberPad7 <code>NumberPad7 = 96</code>
      </li>
      <li>
        NumberPad8 <code>NumberPad8 = 97</code>
      </li>
      <li>
        NumberPad9 <code>NumberPad9 = 98</code>
      </li>
      <li>
        NumberPadComma <code>NumberPadComma = 99</code>
      </li>
      <li>
        NumberPadEnter <code>NumberPadEnter = 100</code>
      </li>
      <li>
        NumberPadEquals <code>NumberPadEquals = 101</code>
      </li>
      <li>
        NumberPadMinus <code>NumberPadMinus = 102</code>
      </li>
      <li>
        NumberPadPeriod <code>NumberPadPeriod = 103</code>
      </li>
      <li>
        NumberPadPlus <code>NumberPadPlus = 104</code>
      </li>
      <li>
        NumberPadSlash <code>NumberPadSlash = 105</code>
      </li>
      <li>
        NumberPadStar <code>NumberPadStar = 106</code>
      </li>
      <li>
        O <code>O = 24</code>
      </li>
      <li>
        Oem102 <code>Oem102 = 107</code>
      </li>
      <li>
        P <code>P = 25</code>
      </li>
      <li>
        PageDown <code>PageDown = 108</code>
      </li>
      <li>
        PageUp <code>PageUp = 109</code>
      </li>
      <li>
        Pause <code>Pause = 110</code>
      </li>
      <li>
        Period <code>Period = 111</code>
      </li>
      <li>
        PlayPause <code>PlayPause = 112</code>
      </li>
      <li>
        Power <code>Power = 113</code>
      </li>
      <li>
        PreviousTrack <code>PreviousTrack = 114</code>
      </li>
      <li>
        PrintScreen <code>PrintScreen = 128</code>
      </li>
      <li>
        Q <code>Q = 26</code>
      </li>
      <li>
        R <code>R = 27</code>
      </li>
      <li>
        Return <code>Return = 117</code>
      </li>
      <li>
        RightAlt <code>RightAlt = 119</code>
      </li>
      <li>
        RightArrow <code>RightArrow = 118</code>
      </li>
      <li>
        RightBracket <code>RightBracket = 115</code>
      </li>
      <li>
        RightControl <code>RightControl = 116</code>
      </li>
      <li>
        RightShift <code>RightShift = 120</code>
      </li>
      <li>
        RightWindowsKey <code>RightWindowsKey = 121</code>
      </li>
      <li>
        S <code>S = 28</code>
      </li>
      <li>
        ScrollLock <code>ScrollLock = 122</code>
      </li>
      <li>
        Semicolon <code>Semicolon = 123</code>
      </li>
      <li>
        Slash <code>Slash = 124</code>
      </li>
      <li>
        Sleep <code>Sleep = 125</code>
      </li>
      <li>
        Space <code>Space = 126</code>
      </li>
      <li>
        Stop <code>Stop = 127</code>
      </li>
      <li>
        T <code>T = 29</code>
      </li>
      <li>
        Tab <code>Tab = 129</code>
      </li>
      <li>
        U <code>U = 30</code>
      </li>
      <li>
        Underline <code>Underline = 130</code>
      </li>
      <li>
        Unknown <code>Unknown = 144</code>
      </li>
      <li>
        Unlabeled <code>Unlabeled = 131</code>
      </li>
      <li>
        UpArrow <code>UpArrow = 132</code>
      </li>
      <li>
        V <code>V = 31</code>
      </li>
      <li>
        W <code>W = 32</code>
      </li>
      <li>
        Wake <code>Wake = 135</code>
      </li>
      <li>
        WebBack <code>WebBack = 136</code>
      </li>
      <li>
        WebFavorites <code>WebFavorites = 137</code>
      </li>
      <li>
        WebForward <code>WebForward = 138</code>
      </li>
      <li>
        WebHome <code>WebHome = 139</code>
      </li>
      <li>
        WebRefresh <code>WebRefresh = 140</code>
      </li>
      <li>
        WebSearch <code>WebSearch = 141</code>
      </li>
      <li>
        WebStop <code>WebStop = 142</code>
      </li>
      <li>
        VolumeDown <code>VolumeDown = 133</code>
      </li>
      <li>
        VolumeUp <code>VolumeUp = 134</code>
      </li>
      <li>
        X <code>X = 33</code>
      </li>
      <li>
        Y <code>Y = 34</code>
      </li>
      <li>
        Yen <code>Yen = 143</code>
      </li>
      <li>
        Z <code>Z = 35</code>
      </li>
    </ul>
  </li>
  <li>
    keyboard<ul>
      <li>
        getKeyDown <code>Boolean getKeyDown (Key key)</code>
      </li>
      <li>
        getKeyUp <code>Boolean getKeyUp (Key key)</code>
      </li>
      <li>
        getPressed <code>Boolean getPressed (Key key)</code>
      </li>
      <li>
        setKey <code>void setKey (Key key,Boolean down)</code>
      </li>
      <li>
        setKeyDown <code>void setKeyDown (Key key)</code>
      </li>
      <li>
        setKeyUp <code>void setKeyUp (Key key)</code>
      </li>
      <li>
        setPressed <code>void setPressed (Key key)</code>
      </li>
    </ul>
  </li>
  <li>
    midi<ul>
      <li>
        data <code>DataGlobal data</code><ul>
          <li>
            buffer <code>Byte[] buffer</code>
          </li>
          <li>
            channel <code>Byte channel</code>
          </li>
          <li>
            status <code>MidiStatus status</code>
          </li>
          <li>
            timestamp <code>Int64 timestamp</code>
          </li>
        </ul>
      </li>
      <li>
        update <code>Event</code>
      </li>
    </ul>
  </li>
  <li>
    MidiStatus <code>Enum</code><ul>
      <li>
        ChannelAftertouch <code>ChannelAftertouch = 13</code>
      </li>
      <li>
        Control <code>Control = 11</code>
      </li>
      <li>
        None <code>None = 0</code>
      </li>
      <li>
        NoteOff <code>NoteOff = 8</code>
      </li>
      <li>
        NoteOn <code>NoteOn = 9</code>
      </li>
      <li>
        PitchBendChange <code>PitchBendChange = 14</code>
      </li>
      <li>
        PolyphonicAftertouch <code>PolyphonicAftertouch = 10</code>
      </li>
      <li>
        ProgramChange <code>ProgramChange = 12</code>
      </li>
    </ul>
  </li>
  <li>
    mouse<ul>
      <li>
        deltaX <code>Double deltaX</code>
      </li>
      <li>
        deltaY <code>Double deltaY</code>
      </li>
      <li>
        getButton <code>Boolean getButton (Int32 button)</code>
      </li>
      <li>
        getPressed <code>Boolean getPressed (Int32 button)</code>
      </li>
      <li>
        leftButton <code>Boolean leftButton</code>
      </li>
      <li>
        middleButton <code>Boolean middleButton</code>
      </li>
      <li>
        rightButton <code>Boolean rightButton</code>
      </li>
      <li>
        setButton <code>void setButton (Int32 button,Boolean pressed)</code>
      </li>
      <li>
        setPressed <code>void setPressed (Int32 button)</code>
      </li>
      <li>
        wheel <code>Int32 wheel</code>
      </li>
      <li>
        wheelDown <code>Boolean wheelDown</code>
      </li>
      <li>
        wheelMax <code>Int32 wheelMax</code>
      </li>
      <li>
        wheelUp <code>Boolean wheelUp</code>
      </li>
    </ul>
  </li>
  <li>
    NunchuckButtons <code>Enum</code><ul>
      <li>
        C <code>C = 2</code>
      </li>
      <li>
        Z <code>Z = 1</code>
      </li>
    </ul>
  </li>
  <li>
    oculusVR<ul>
      <li>
        center <code>void center ()</code>
      </li>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        x <code>Single x</code>
      </li>
      <li>
        y <code>Single y</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
      <li>
        z <code>Single z</code>
      </li>
    </ul>
  </li>
  <li>
    ppJoy<ul>
      <li>
        setAxis <code>void setAxis (AxisTypes axisType,Int32 value)</code>
      </li>
      <li>
        setButton <code>void setButton (Int32 button,Boolean pressed)</code>
      </li>
      <li>
        setPressed <code>void setPressed (Int32 button)</code>
      </li>
      <li>
        setRange <code>void setRange (Int32 lowerRange,Int32 upperRange)</code>
      </li>
    </ul>
  </li>
  <li>
    speech<ul>
      <li>
        said <code>Boolean said (String text)</code>
      </li>
      <li>
        said <code>Boolean said (String text,Single confidence)</code>
      </li>
      <li>
        say <code>void say (String text)</code>
      </li>
      <li>
        selectVoice <code>void selectVoice (String name)</code>
      </li>
    </ul>
  </li>
  <li>
    system<ul>
      <li>
        setThreadTiming <code>void setThreadTiming (TimingTypes timing)</code>
      </li>
      <li>
        threadExecutionInterval <code>Int32 threadExecutionInterval</code>
      </li>
    </ul>
  </li>
  <li>
    TimingTypes <code>Enum</code><ul>
      <li>
        HighresSystemTimer <code>HighresSystemTimer = 3</code>
      </li>
      <li>
        SystemTimer <code>SystemTimer = 1</code>
      </li>
      <li>
        ThreadYield <code>ThreadYield = 2</code>
      </li>
    </ul>
  </li>
  <li>
    trackIR<ul>
      <li>
        pitch <code>Single pitch</code>
      </li>
      <li>
        roll <code>Single roll</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        x <code>Single x</code>
      </li>
      <li>
        y <code>Single y</code>
      </li>
      <li>
        yaw <code>Single yaw</code>
      </li>
      <li>
        z <code>Single z</code>
      </li>
    </ul>
  </li>
  <li>
    Units <code>Enum</code><ul>
      <li>
        Degrees <code>Degrees = 1</code>
      </li>
      <li>
        Radians <code>Radians = 2</code>
      </li>
    </ul>
  </li>
  <li>
    wiimote<ul>
      <li>
        acceleration <code>AccelerationGlobal acceleration</code><ul>
          <li>
            calibrated <code>Event</code>
          </li>
          <li>
            update <code>Event</code>
          </li>
          <li>
            x <code>Double x</code>
          </li>
          <li>
            y <code>Double y</code>
          </li>
          <li>
            z <code>Double z</code>
          </li>
        </ul>
      </li>
      <li>
        ahrs <code>EulerAngles ahrs</code><ul>
          <li>
            pitch <code>Double pitch</code>
          </li>
          <li>
            roll <code>Double roll</code>
          </li>
          <li>
            yaw <code>Double yaw</code>
          </li>
        </ul>
      </li>
      <li>
        buttons <code>WiimoteButtonState buttons</code><ul>
          <li>
            button_down <code>Boolean button_down (WiimoteButtons b)</code>
          </li>
          <li>
            button_pressed <code>Boolean button_pressed (WiimoteButtons b)</code>
          </li>
          <li>
            update <code>Event</code>
          </li>
        </ul>
      </li>
      <li>
        enable <code>void enable (WiimoteCapabilities flags)</code>
      </li>
      <li>
        motionplus <code>MotionPlusGlobal motionplus</code><ul>
          <li>
            calibrated <code>Event</code>
          </li>
          <li>
            pitch_left <code>Double pitch_left</code>
          </li>
          <li>
            roll_left <code>Double roll_left</code>
          </li>
          <li>
            update <code>Event</code>
          </li>
          <li>
            yaw_down <code>Double yaw_down</code>
          </li>
        </ul>
      </li>
      <li>
        nunchuck <code>NunchuckGlobal nunchuck</code><ul>
          <li>
            acceleration <code>Acceleration acceleration</code><ul>
              <li>
                x <code>Double x</code>
              </li>
              <li>
                y <code>Double y</code>
              </li>
              <li>
                z <code>Double z</code>
              </li>
            </ul>
          </li>
          <li>
            buttons <code>NunchuckButtonState buttons</code><ul>
              <li>
                button_down <code>Boolean button_down (NunchuckButtons b)</code>
              </li>
            </ul>
          </li>
          <li>
            stick <code>NunchuckStick stick</code><ul>
              <li>
                x <code>Double x</code>
              </li>
              <li>
                y <code>Double y</code>
              </li>
            </ul>
          </li>
          <li>
            update <code>Event</code>
          </li>
        </ul>
      </li>
    </ul>
  </li>
  <li>
    WiimoteButtons <code>Enum</code><ul>
      <li>
        A <code>A = 8</code>
      </li>
      <li>
        B <code>B = 4</code>
      </li>
      <li>
        DPadDown <code>DPadDown = 1024</code>
      </li>
      <li>
        DPadLeft <code>DPadLeft = 256</code>
      </li>
      <li>
        DPadRight <code>DPadRight = 512</code>
      </li>
      <li>
        DPadUp <code>DPadUp = 2048</code>
      </li>
      <li>
        Home <code>Home = 128</code>
      </li>
      <li>
        Minus <code>Minus = 16</code>
      </li>
      <li>
        One <code>One = 2</code>
      </li>
      <li>
        Plus <code>Plus = 4096</code>
      </li>
      <li>
        Two <code>Two = 1</code>
      </li>
    </ul>
  </li>
  <li>
    WiimoteCapabilities <code>Enum</code><ul>
      <li>
        Extension <code>Extension = 4</code>
      </li>
      <li>
        IR <code>IR = 8</code>
      </li>
      <li>
        MotionPlus <code>MotionPlus = 2</code>
      </li>
      <li>
        None <code>None = 0</code>
      </li>
    </ul>
  </li>
  <li>
    vJoy<ul>
      <li>
        axisMax <code>Int32 axisMax</code>
      </li>
      <li>
        continuousPovMax <code>Int32 continuousPovMax</code>
      </li>
      <li>
        dial <code>Int32 dial</code>
      </li>
      <li>
        rx <code>Int32 rx</code>
      </li>
      <li>
        ry <code>Int32 ry</code>
      </li>
      <li>
        rz <code>Int32 rz</code>
      </li>
      <li>
        setAnalogPov <code>void setAnalogPov (Int32 pov,Int32 value)</code>
      </li>
      <li>
        setButton <code>void setButton (Int32 button,Boolean pressed)</code>
      </li>
      <li>
        setDigitalPov <code>void setDigitalPov (Int32 pov,VJoyPov direction)</code>
      </li>
      <li>
        setPressed <code>void setPressed (Int32 button)</code>
      </li>
      <li>
        slider <code>Int32 slider</code>
      </li>
      <li>
        version <code>VJoyVersionGlobal version</code><ul>
          <li>
            api <code>UInt32 api</code>
          </li>
          <li>
            driver <code>UInt32 driver</code>
          </li>
        </ul>
      </li>
      <li>
        x <code>Int32 x</code>
      </li>
      <li>
        y <code>Int32 y</code>
      </li>
      <li>
        z <code>Int32 z</code>
      </li>
    </ul>
  </li>
  <li>
    VJoyPov <code>Enum</code><ul>
      <li>
        Down <code>Down = 2</code>
      </li>
      <li>
        Left <code>Left = 3</code>
      </li>
      <li>
        Nil <code>Nil = -1</code>
      </li>
      <li>
        Right <code>Right = 1</code>
      </li>
      <li>
        Up <code>Up = 0</code>
      </li>
    </ul>
  </li>
  <li>
    vuzix<ul>
      <li>
        continuousYawMode <code>Boolean continuousYawMode</code>
      </li>
      <li>
        DataUnits <code>VuzixDataUnits DataUnits</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        x <code>Double x</code>
      </li>
      <li>
        y <code>Double y</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
      <li>
        z <code>Double z</code>
      </li>
    </ul>
  </li>
  <li>
    VuzixDataUnits <code>Enum</code><ul>
      <li>
        DEGREES <code>DEGREES = 1</code>
      </li>
      <li>
        RADIANS <code>RADIANS = 2</code>
      </li>
      <li>
        RAW <code>RAW = 0</code>
      </li>
    </ul>
  </li>
  <li>
    xbox360<ul>
      <li>
        a <code>Boolean a</code>
      </li>
      <li>
        b <code>Boolean b</code>
      </li>
      <li>
        back <code>Boolean back</code>
      </li>
      <li>
        down <code>Boolean down</code>
      </li>
      <li>
        left <code>Boolean left</code>
      </li>
      <li>
        leftShoulder <code>Boolean leftShoulder</code>
      </li>
      <li>
        leftStickX <code>Double leftStickX</code>
      </li>
      <li>
        leftStickY <code>Double leftStickY</code>
      </li>
      <li>
        leftThumb <code>Boolean leftThumb</code>
      </li>
      <li>
        leftTrigger <code>Double leftTrigger</code>
      </li>
      <li>
        right <code>Boolean right</code>
      </li>
      <li>
        rightShoulder <code>Boolean rightShoulder</code>
      </li>
      <li>
        rightStickX <code>Double rightStickX</code>
      </li>
      <li>
        rightStickY <code>Double rightStickY</code>
      </li>
      <li>
        rightThumb <code>Boolean rightThumb</code>
      </li>
      <li>
        rightTrigger <code>Double rightTrigger</code>
      </li>
      <li>
        start <code>Boolean start</code>
      </li>
      <li>
        up <code>Boolean up</code>
      </li>
      <li>
        x <code>Boolean x</code>
      </li>
      <li>
        y <code>Boolean y</code>
      </li>
    </ul>
  </li>
  <li>
    yei<ul>
      <li>
        button0 <code>Boolean button0</code>
      </li>
      <li>
        button1 <code>Boolean button1</code>
      </li>
      <li>
        pitch <code>Double pitch</code>
      </li>
      <li>
        roll <code>Double roll</code>
      </li>
      <li>
        tareSensor <code>void tareSensor ()</code>
      </li>
      <li>
        update <code>Event</code>
      </li>
      <li>
        yaw <code>Double yaw</code>
      </li>
    </ul>
  </li>
</ul>