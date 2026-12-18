
#
# This file is part of the ATC-pie project,
# an air traffic control simulation program.
# 
# Copyright (C) 2015  Michael Filhol <mickybadia@gmail.com>
#
# This program is free software; you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation; either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
# See the GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program; if not, write to the Free Software Foundation,
# Inc., 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301  USA
#

# First things first
UI_FILES:=mainWindow.py launcherDialog.py

# Central panels
UI_FILES:=$(UI_FILES) radarScopePanel.py stripRackPanel.py looseStripPanel.py
UI_FILES:=$(UI_FILES) cpdlcPanel.py teachingPanel.py

# Side docks
UI_FILES:=$(UI_FILES) atcListPanel.py atcTextChatPanel.py fplPanel.py instructionPanel.py
UI_FILES:=$(UI_FILES) navigatorPanel.py notepadPanel.py notifierPanel.py radioPanel.py
UI_FILES:=$(UI_FILES) selectionInfoPanel.py textRadioPanel.py towerViewCtrlPanel.py weatherPanel.py

# Dialog boxes
UI_FILES:=$(UI_FILES) stripDetailsDialog.py fplDetailsDialog.py discardedStripsDialog.py
UI_FILES:=$(UI_FILES) locInfoDialog.py statsDialog.py atisDialog.py recordTimelineDialog.py
UI_FILES:=$(UI_FILES) positionDrawingDialog.py routeSpecsLostDialog.py aboutDialog.py
UI_FILES:=$(UI_FILES) routeDialog.py depClearanceDialog.py editRackDialog.py rackVisibilityDialog.py
UI_FILES:=$(UI_FILES) adSfcUseDialog.py cpdlcXfrOptionsDialog.py createTrafficDialog.py
UI_FILES:=$(UI_FILES) generalSettingsDialog.py locationSettingsDialog.py soloRuntimeSettingsDialog.py
UI_FILES:=$(UI_FILES) soloSystemSettingsDialog.py fgSystemSettingsDialog.py fsdSystemSettingsDialog.py
UI_FILES:=$(UI_FILES) fgfsViewersSettingsDialog.py viewpointsSettingsDialog.py voiceSettingsDialog.py
UI_FILES:=$(UI_FILES) startSoloAdDialog.py startSoloCtrDialog.py startFgSessionDialog.py startFsdDialog.py
UI_FILES:=$(UI_FILES) startStudentSessionDialog.py startTeacherSessionDialog.py startPlaybackSessionDialog.py

# Misc. widgets and windows
UI_FILES:=$(UI_FILES) airportSearchWidget.py radioWidget.py routeEditWidget.py selectionInfoToolbarWidget.py
UI_FILES:=$(UI_FILES) helipadParamsWidget.py rwyParamsWidget.py weatherDispWidget.py xpdrCodeSelectorWidget.py
UI_FILES:=$(UI_FILES) alarmClocksPanel.py cpdlcDialoguePanel.py playbackCtrlPanel.py quickReference.py unitConvPanel.py


.PHONY: all
all: $(UI_FILES)

%.py : %.ui
	pyuic5 -o $@ $<
