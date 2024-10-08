# lib/type.ts

export type AppStep =
  | 'home'
  | 'setting'
  | 'setup'
  | 'stand-by'
  | 'explain'
  | 'trial'
  | 'pre-task'
  | 'task'
  | 'post-task';

export interface AppSetting {
  backCount: number;
  taskSet: number[][];
  visibleTime: number; // ms
  waitTime: number; // ms
  sessionChangeTime: number; // ms
}

export interface Result {
  sessionIndex: number;
  number: number;
  submitCode: string | undefined;
  duration: number;
}

export interface Subject {
  subjectId: string; // uuid
  subjectLabel: string; // anything
  result: Result[];
}

# page/explain.tsx

import React from 'react';
import { AppSetting, AppStep } from '../lib/type';

export default function explain({
  appSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>과제 설명</div>
      <button type="button" onClick={() => setAppStep('trial')}>
        start
      </button>
    </>
  );
}

# page/home.tsx

import React from 'react';
import { AppStep } from '../lib/type';

export default function home({
  setAppStep,
}: {
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>과제 제목 & 설명 링크</div>
      <button type="button" onClick={() => setAppStep('setup')}>
        start
      </button>
    </>
  );
}

# page/postTask.tsx

import React from 'react';
import { AppStep } from '../lib/type';

export default function postTask({
  startDate,
  setAppStep,
}: {
  startDate: Date;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  console.log(startDate);
  return (
    <>
      <div>this is post-task page</div>
      <button type="button" onClick={() => setAppStep('home')}>
        go Home
      </button>
    </>
  );
}

# page/preTask.tsx

import React from 'react';
import { AppStep } from '../lib/type';

export default function preTask({
  setAppStep,
}: {
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>this is pre-task page</div>
      <button type="button" onClick={() => setAppStep('task')}>
        do task
      </button>
    </>
  );
}

# page/setting.tsx

import React from 'react';
import { AppSetting, AppStep } from '../lib/type';

export default function setting({
  appSetting,
  setAppSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppSetting: React.Dispatch<React.SetStateAction<AppSetting>>;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return <div>this is setting page</div>;
}

# page/setting.tsx

import React, { ChangeEvent, useRef } from 'react';
import { v4 as uuid } from 'uuid';
import { AppStep, Subject } from '../lib/type';

export default function setup({
  setSubject,
  setAppStep,
}: {
  setSubject: React.Dispatch<React.SetStateAction<Subject>>;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const inputRef = useRef<string>('');

  const initializeSubject = () => {
    setSubject({
      subjectId: uuid(),
      subjectLabel: inputRef.current,
      result: [],
    });
  };

  return (
    <>
      <div>사용자 설정 화면</div>
      <input
        type="text"
        placeholder="Enter Subject Name"
        onChange={(e: ChangeEvent<HTMLInputElement>) => {
          inputRef.current = e.target.value;
        }}
      />
      <button
        type="button"
        onClick={() => {
          initializeSubject();
          setAppStep('stand-by');
        }}
      >
        complete
      </button>
    </>
  );
}

# page/standby.tsx

import React from 'react';
import { AppStep, Subject } from '../lib/type';

export default function standBy({
  subject,
  setAppStep,
}: {
  subject: Subject;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>대기 화면 & 이름 재설정 버튼</div>
      <div>Subject Name: {subject.subjectLabel}</div>
      <button type="button" onClick={() => setAppStep('explain')}>
        start
      </button>
    </>
  );
}

# page/task.tsx

import React, { useEffect, useRef, useState } from 'react';
import { Result, AppSetting, AppStep, Subject } from '../lib/type';

export default function task({
  appStep,
  appSetting,
  setAppStep,
}: {
  appStep: AppStep;
  appSetting: AppSetting;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
  setSubject: React.Dispatch<React.SetStateAction<Subject>>;
}) {
  const { taskSet, waitTime, visibleTime, sessionChangeTime } = appSetting;
  const [sessionIndex, setSessionIndex] = useState<number>(0);
  const [index, setIndex] = useState<number>(0);
  const [isVisible, setIsVisible] = useState<boolean>(false);
  const [isSessionChanging, setIsSessionChanging] = useState<boolean>(false);
  const visibleTimer = useRef<number>();
  const sessionChangeTimer = useRef<number>();
  const isSubmittedRef = useRef<string | undefined>(undefined);
  const initialTimeRef = useRef<number>(0);
  const durationRef = useRef<number>(0);
  const resultListRef = useRef<Result[]>([]);

  const getDisplayedValue = () => {
    if (isSessionChanging) {
      return 'session changing';
    }
    return isVisible ? taskSet[sessionIndex].at(index) : '+';
  };

  const saveResult = () => {
    if (index === 0) return;

    const result: Result = {
      sessionIndex,
      number: taskSet[sessionIndex][index - 1],
      submitCode: isSubmittedRef.current,
      duration: durationRef.current,
    };
    resultListRef.current.push(result);
  };

  useEffect(() => {
    if (index >= taskSet[sessionIndex].length) {
      return undefined;
    }

    visibleTimer.current = window.setTimeout(() => {
      saveResult();

      setIsVisible(true);
      initialTimeRef.current = window.performance.now();
      isSubmittedRef.current = undefined;
      durationRef.current = -1;

      visibleTimer.current = window.setTimeout(() => {
        setIsVisible(false);
        setIndex((prev) => prev + 1);
      }, visibleTime);
    }, waitTime);

    return () => {
      window.clearTimeout(visibleTimer.current);
    };
  }, [index]);

  // session change
  useEffect(() => {
    if (index < taskSet[sessionIndex].length) {
      return undefined;
    }

    if (sessionIndex < taskSet.length - 1) {
      sessionChangeTimer.current = window.setTimeout(() => {
        setIsSessionChanging(true);
        saveResult();
        sessionChangeTimer.current = window.setTimeout(() => {
          setIsSessionChanging(false);
          setSessionIndex((prev) => prev + 1);
          setIndex(0);
        }, sessionChangeTime);
      }, waitTime);
    } else {
      sessionChangeTimer.current = window.setTimeout(() => {
        saveResult();
        if (appStep === 'trial') {
          setAppStep('pre-task');
        } else if (appStep === 'task') {
          setAppStep('post-task');
        }
      }, waitTime);
    }

    return () => window.clearTimeout(sessionChangeTimer.current);
  }, [index]);

  // key event
  useEffect(() => {
    const onKeydown = (e: KeyboardEvent) => {
      e.preventDefault();
      if (isSubmittedRef.current || isSessionChanging) return; //

      if (e.code === 'ControlLeft' || e.code === 'ControlRight') {
        isSubmittedRef.current = e.code;
        durationRef.current = window.performance.now() - initialTimeRef.current;
      }
    };
    window.addEventListener('keydown', onKeydown);

    return () => window.removeEventListener('keydown', onKeydown);
  }, [isSessionChanging]);

  return (
    <>
      <div>this is task page</div>
      <div>{getDisplayedValue()}</div>
    </>
  );
}

# App.tsx

import { useState, useRef, useEffect } from 'react';
import Home from './page/home';
import Setup from './page/setup';
import StandBy from './page/standBy';
import Explain from './page/explain';
import PreTask from './page/preTask';
import Task from './page/task';
import PostTask from './page/postTask';
import Setting from './page/setting';
import { AppSetting, AppStep, Subject } from './lib/type';

const INITIAL_APP_SETTING: AppSetting = {
  backCount: 2,
  taskSet: [
    [1, 2, 3],
    [4, 5, 6],
  ],
  visibleTime: 300,
  waitTime: 1000,
  sessionChangeTime: 5000,
};

const INITIAL_SUBJECT: Subject = {
  subjectId: '',
  subjectLabel: '',
  result: [],
};

// task refactoring 필요

function App() {
  const [appStep, setAppStep] = useState<AppStep>('home');
  const [appSetting, setAppSetting] = useState<AppSetting>(INITIAL_APP_SETTING);
  const [subject, setSubject] = useState<Subject>(INITIAL_SUBJECT);
  const date = useRef<Date>(new Date());

  useEffect(() => {
    if (appStep !== 'task') return;
    date.current = new Date();
  }, [appStep]);

  return (
    <main>
      <div>Home 버튼 & Settings 버튼 </div>
      <div>
        {appStep === 'home' && <Home setAppStep={setAppStep} />}
        {appStep === 'setup' && (
          <Setup setSubject={setSubject} setAppStep={setAppStep} />
        )}
        {appStep === 'stand-by' && (
          <StandBy subject={subject} setAppStep={setAppStep} />
        )}
        {appStep === 'explain' && (
          <Explain appSetting={appSetting} setAppStep={setAppStep} />
        )}
        {appStep === 'trial' && (
          <Task
            appStep="trial"
            appSetting={appSetting}
            setAppStep={setAppStep}
            setSubject={setSubject}
          />
        )}
        {appStep === 'pre-task' && <PreTask setAppStep={setAppStep} />}
        {appStep === 'task' && (
          <Task
            appStep="task"
            appSetting={appSetting}
            setAppStep={setAppStep}
            setSubject={setSubject}
          />
        )}
        {appStep === 'post-task' && (
          <PostTask startDate={date.current} setAppStep={setAppStep} />
        )}
        {appStep === 'setting' && (
          <Setting
            appSetting={appSetting}
            setAppSetting={setAppSetting}
            setAppStep={setAppStep}
          />
        )}
      </div>
    </main>
  );
}

export default App;
