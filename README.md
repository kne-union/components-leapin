<!--START_SECTION:DOC_MD-->

# Auth

### 概述

提供手机号或者邮箱认证


### 示例

#### 示例样式

```scss
.example-driver-preview {
  background: #f6f7f9;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _Auth(@components/Auth)

```jsx
const { default: Auth } = _Auth;
const BaseExample = () => {
  return (
    <Auth
      title="Welcome to
Senior Product Manager
Al video interview"
    />
  );
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# ButtonFooter

### 概述

页面底部按钮


### 示例

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _ButtonFooter(@components/ButtonFooter)

```jsx
const { default: ButtonFooter } = _ButtonFooter;
const BaseExample = () => {
  return <ButtonFooter />;
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# Countdown

### 概述

倒计时


### 示例

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _Countdown(@components/Countdown),antd(antd)

```jsx
const { default: Countdown } = _Countdown;
const { Button, Flex } = antd;
const { useRef } = React;
const BaseExample = () => {
  const ref = useRef(null);
  return (
    <Flex gap={10}>
      <Countdown
        ref={ref}
        onProgress={time => {
          console.log(time);
        }}
        onComplete={() => {
          console.log('complete');
        }}
      />

      <Button
        onClick={() => {
          ref.current.restart();
        }}
      >
        重新开始
      </Button>
      <Button
        onClick={() => {
          ref.current.pause();
        }}
      >
        暂停
      </Button>
      <Button
        onClick={() => {
          ref.current.start();
        }}
      >
        开始
      </Button>
    </Flex>
  );
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# FontLoader

### 概述

字体加载器


### 示例

#### 示例样式

```scss
.example-driver-preview {
  background: #f6f7f9;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _FontLoader(@components/FontLoader),remoteLoader(@kne/remote-loader),reactFetch(@kne/react-fetch),antd(antd)

```jsx
const { default: FontLoader } = _FontLoader;
const { createWithRemoteLoader } = remoteLoader;
const { default: Fetch } = reactFetch;
const { Space, Typography, Slider } = antd;
const { useState } = React;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Icon']
})(({ remoteModules }) => {
  const [Icon] = remoteModules;
  const [value, setValue] = useState(30);
  return (
    <Space direction="vertical">
      <Space>
        <div>调整大小:</div>
        <Slider style={{ width: 100 }} max={60} min={12} value={value} onChange={setValue} />
        <div>{value}px</div>
      </Space>
      <FontLoader>
        {({ path }) => {
          return (
            <Fetch
              url={path + '/iconfont.json'}
              ignoreSuccessState
              render={({ data }) => {
                const list = data.glyphs;
                return (
                  <Space wrap align="top" size="large">
                    {list.map(({ name, font_class }) => {
                      return (
                        <Space className="item" direction="vertical" align="center" key={name}>
                          <Icon type={font_class} size={value} colorful />
                          <Typography.Text
                            copyable={{
                              text: '<Icon type="' + font_class + '" size={' + value + '} colorful />'
                            }}
                          >
                            {font_class}
                          </Typography.Text>
                          <div>{name}</div>
                        </Space>
                      );
                    })}
                  </Space>
                );
              }}
            />
          );
        }}
      </FontLoader>
    </Space>
  );
});

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# MainPanel

### 概述

一个容器


### 示例

#### 示例样式

```scss
.example-driver-preview {
  background: #f6f7f9;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _MainPanel(@components/MainPanel)

```jsx
const { default: MainPanel } = _MainPanel;
const BaseExample = () => {
  return (
    <MainPanel
      title="Welcome to
Senior Product Manager
Al video interview"
    >
      哈哈哈哈
    </MainPanel>
  );
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# PageDetail

### 概述

职位详情


### 示例(全屏)

#### 示例样式

```scss
.example-driver-preview {
  background: #f6f7f9;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _JobDetail(@components/PageDetail)

```jsx
const { default: JobDetail } = _JobDetail;
const BaseExample = () => {
  return (
    <JobDetail
      name="Senior Product Manager"
      options={[
        {
          children: 'Singapore'
        },
        {
          children: '5+Years'
        },
        {
          children: "Master's Degree"
        }
      ]}
      buttons={[
        {
          children: 'Practice Questions'
        },
        {
          type: 'primary',
          children: 'Start Interview'
        }
      ]}
      sections={[
        {
          title: 'Job Description',
          children:
            'LeapIn is a Next-Gen Skills-based Talent Intelligence Platform that enables companies to build agile workforce plans to transform the future workforce. Headquarter base in Singapore with office in Shanghai.   Our mission is to create an equal and inclusive talent world where everyone has access to work regardless of background, gender, or religion.   We have developed a skills-based talent intelligence platform that empowers leaders to leverage sophisticated data and skills insights to build the best team with the right talent at the right time.  Why us  LeapIn boasts a talented team of machine learnings, engineers and business-driven folk. We are passionate about technology and how it can transform people’s lives. We pride ourselves on providing cutting edge solutions in hiring and talent development.  We’re looking for an outstanding Senior Product Manager who’s excited about building the next generation of talent experience. In this role, you’ll have the opportunity to work with a world-class to revolutionize the future workforce.'
        },
        {
          title: 'Job Requirements',
          children:
            'Responsibilities/Duties  1. Own the creation, roadmap, and features definition for part of our product portfolio  2. Work alongside with CEO to develop product vision, management and execution-short term and long-term strategic vision, product strategy  3. Collaborate with all teams; Dev, Data, Integration, Sales, CS, and UX to create a competitive product  4. Own both front-end and back-end product modules  5. Manage product backlog and prioritization to drive the successful rollout of features. 6. Own the product lifecycle from definition to client delivery with extreme quality demands 7. Deeply creative and resourceful in your approach to solving problems elegantly  8. Able to translate high-level concepts into user flows and detailed implementation  9. Committed to delivering a fantastic user experience  10. A strong communicator, able to make a compelling case for your point of view  11. Design and implement testing frameworks    Desired Expertise & Experience  1. 6+ years of experience as a product manager in Saas or HR industry  2. A team player with curious and constantly learning  3. Ability to stand up an organization and hire engineering talent  4. An entrepreneurial spirit that is flexible, experimental, and resourceful  5. Good command of English'
        }
      ]}
      rightOptions={{
        name: 'LeapIn',
        logo: { src: '/favicon.svg' },
        homepage: 'https://www.leapin-ai.com',
        images: [{ src: '/images/1.jpg' }, { src: '/images/2.jpg' }, { src: '/images/3.png' }],
        options: [
          {
            children: '50 Employee'
          },
          {
            children: 'https://www.leapin-ai.com'
          },
          {
            children: '21 Collyer Quay,Singapore'
          }
        ]
      }}
    />
  );
};

render(<BaseExample />);

```

- 这里填写示例标题
- 这里填写示例说明
- _JobDetail(@components/PageDetail)

```jsx
const { Header } = _JobDetail;
const BaseExample = () => {
  return (
    <Header
      name="Senior Product Manager"
      options={[
        {
          children: 'Singapore'
        },
        {
          children: '5+Years'
        },
        {
          children: "Master's Degree"
        }
      ]}
      buttons={[
        {
          children: 'Practice Questions'
        },
        {
          type: 'primary',
          children: 'Start Interview'
        }
      ]}
    />
  );
};

render(<BaseExample />);

```

- 这里填写示例标题
- 这里填写示例说明
- _JobDetail(@components/PageDetail)

```jsx
const { Detail } = _JobDetail;
const BaseExample = () => {
  return (
    <Detail
      sections={[
        {
          title: 'Job Description',
          children:
            'LeapIn is a Next-Gen Skills-based Talent Intelligence Platform that enables companies to build agile workforce plans to transform the future workforce. Headquarter base in Singapore with office in Shanghai.   Our mission is to create an equal and inclusive talent world where everyone has access to work regardless of background, gender, or religion.   We have developed a skills-based talent intelligence platform that empowers leaders to leverage sophisticated data and skills insights to build the best team with the right talent at the right time.  Why us  LeapIn boasts a talented team of machine learnings, engineers and business-driven folk. We are passionate about technology and how it can transform people’s lives. We pride ourselves on providing cutting edge solutions in hiring and talent development.  We’re looking for an outstanding Senior Product Manager who’s excited about building the next generation of talent experience. In this role, you’ll have the opportunity to work with a world-class to revolutionize the future workforce.'
        },
        {
          title: 'Job Requirements',
          children:
            'Responsibilities/Duties  1. Own the creation, roadmap, and features definition for part of our product portfolio  2. Work alongside with CEO to develop product vision, management and execution-short term and long-term strategic vision, product strategy  3. Collaborate with all teams; Dev, Data, Integration, Sales, CS, and UX to create a competitive product  4. Own both front-end and back-end product modules  5. Manage product backlog and prioritization to drive the successful rollout of features. 6. Own the product lifecycle from definition to client delivery with extreme quality demands 7. Deeply creative and resourceful in your approach to solving problems elegantly  8. Able to translate high-level concepts into user flows and detailed implementation  9. Committed to delivering a fantastic user experience  10. A strong communicator, able to make a compelling case for your point of view  11. Design and implement testing frameworks    Desired Expertise & Experience  1. 6+ years of experience as a product manager in Saas or HR industry  2. A team player with curious and constantly learning  3. Ability to stand up an organization and hire engineering talent  4. An entrepreneurial spirit that is flexible, experimental, and resourceful  5. Good command of English'
        }
      ]}
    />
  );
};

render(<BaseExample />);

```

- 这里填写示例标题
- 这里填写示例说明
- _JobDetail(@components/PageDetail)

```jsx
const { Company } = _JobDetail;
const BaseExample = () => {
  return (
    <Company
      name="LeapIn"
      logo={{ src: '/favicon.svg' }}
      homepage="https://www.leapin-ai.com"
      images={[{ src: '/images/1.jpg' }, { src: '/images/2.jpg' }, { src: '/images/3.png' }]}
      options={[
        {
          children: '50 Employee'
        },
        {
          children: 'https://www.leapin-ai.com'
        },
        {
          children: '21 Collyer Quay,Singapore'
        }
      ]}
    />
  );
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# VerificationCodeButton

### 概述

发送验证码


### 示例

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _VerificationCodeButton(@components/VerificationCodeButton),remoteLoader(@kne/remote-loader)

```jsx
const { default: VerificationCodeButton } = _VerificationCodeButton;
const { createWithRemoteLoader } = remoteLoader;
const BaseExample = createWithRemoteLoader({
  modules: ['components-core:FormInfo']
})(({ remoteModules }) => {
  const [FormInfo] = remoteModules;
  const { Form } = FormInfo;
  const { Input } = FormInfo.fields;
  return (
    <Form>
      <Input name="email" label="Email" realtime />
      <VerificationCodeButton target={{ name: 'email' }}>Send</VerificationCodeButton>
    </Form>
  );
});

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

<!--END_SECTION:DOC_MD-->
